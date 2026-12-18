# Checkpointing & Logging Long Runs

A container can stop for reasons unrelated to faulty code: the runtime limit,
idle culling, preemption, and maintenance. Checkpoint and log a long or
unattended run so that it can resume after a stop and so that its logs show
what happened. If your run can be preempted, see
[Responding to the Termination Warning](responding-to-the-termination-warning.md)
for how to read the warning and checkpoint on it.

## What Can End a Run

| Cause | Warning | Where it is documented |
|---|---|---|
| The runtime limit: 6 hours by default, 12 if set at launch | None; the pod reports `DeadlineExceeded` | [The Runtime Limit](job-modes-and-limits.md#the-runtime-limit) |
| Idle culling, once the GPU stops being used | Yes; a warning comes first, and the status is recorded on the pod | [What Counts as Idle](../gpu-access/what-ends-a-session.md#what-counts-as-idle) |
| Preemption, once the session is past its runtime guarantee and its GPU is needed | Usually; about 15 minutes of notice, readable by the job itself | [Preemption](../gpu-access/what-ends-a-session.md#preemption) |
| Eviction, when the reservation is cancelled or given to a teammate | None | [Eviction](../gpu-access/what-ends-a-session.md#eviction) |
| Quarterly maintenance | Notice in advance, not on the pod; all running jobs end | [Scheduled Maintenance](../reference/policy.md#scheduled-maintenance) |

None of these stops is a fault in the code. Weekly maintenance usually does not
affect running jobs.

> [!WARNING]
> The runtime limit, an eviction, and quarterly maintenance are not
> announced on the pod. The runtime limit stops the container at its deadline
> with no prior warning and no signal to catch. Quarterly maintenance
> ends every running job. Work that is not on disk before any of them
> arrives is lost.

Preemption and idle culling are announced on the pod, where a running program
can read them. The reservation controller marks a session it may need to stop
minutes before stopping it, and the idle culler records a status and a projected
deadline in the same way. See
[The Termination Warning](responding-to-the-termination-warning.md#the-termination-warning)
for the controller's mark and
[Idle Culler Annotations](responding-to-the-termination-warning.md#idle-culler-annotations)
for the culler's.

## Checkpointing

A **checkpoint** is a saved copy of enough state to resume a run, written on a
chosen schedule. For a training run, that usually means the model weights, the
optimizer state, and the epoch or step counter. A job that cannot resume from a
checkpoint restarts from the beginning after an interruption. See
[What a Resumable Checkpoint Contains](#what-a-resumable-checkpoint-contains)
for the full set of components.

### Checkpoint Location

Write checkpoints to your own home directory, not to `public/` or `teams/`,
whose quota serves the whole class. Home persists between containers, and the
container and the login node share a filesystem, so a checkpoint written by a
job is readable from the login node after the pod is gone. A path inside the
container that is not a mounted directory is lost with the pod. See
[Where Files Live](../workspaces-and-storage/your-files-and-quotas.md#where-files-live)
for directory locations.

### Wall-Clock Schedule

Checkpointing on wall-clock time, rather than only at the end of each epoch,
bounds the work an interruption can lose. The runtime limit ends a run
regardless of epoch boundaries, and with per-epoch checkpoints an epoch that
takes 90 minutes loses 90 minutes of work at each interruption. A checkpoint
written every 15 or 30 minutes limits the loss to that interval, at little cost.
See [Checkpoint Frequency](responding-to-the-termination-warning.md#checkpoint-frequency)
for setting the interval from the cost of a checkpoint.

### Automatic Resume

A script that finds the newest checkpoint at startup and continues from it
resumes after an interruption without anyone present. You have to supply a
`--resume` flag by hand at each restart.

### Number of Checkpoints Kept

Checkpoints are large, and home directories have quotas. See
[Workspace and Personal Quotas](../workspaces-and-storage/your-files-and-quotas.md#workspace-and-personal-quotas).
Bound the number of checkpoints kept. The last two and the best one are usually
enough.

> [!WARNING]
> **Delete the old checkpoint last**
> Delete an old checkpoint only after the new one is complete. A job that
> deletes the old checkpoint first can lose all saved progress to one
> interruption during the save.

## What a Resumable Checkpoint Contains

A checkpoint that holds only the model weights does not resume the same run.
Each component in this table other than the weights is state the optimizer or
the data pipeline carries. Omitting one shows as a jump in the loss curve at the
point of resume.

| Component | Call | Notes |
|---|---|---|
| Model weights | `model.state_dict()` | Under `torch.compile` the keys gain an `_orig_mod.` prefix. Saving `model._orig_mod.state_dict()`, or stripping the prefix on load, keeps the checkpoint loadable by an uncompiled model |
| Optimizer | `optimizer.state_dict()` | The largest component. Adam and AdamW carry two `fp32` moments, so optimizer state is commonly 2 to 3× the model in bytes |
| Learning-rate scheduler | `scheduler.state_dict()` | Cheap to save. Without it, a warmup or cosine schedule restarts from the beginning |
| Mixed-precision scaler | `scaler.state_dict()` | `torch.amp.GradScaler` holds an adaptive loss scale. A resume without it re-converges through a few skipped steps |
| Step and epoch counters | Kept by the training script | The position a resume is expressed in |
| Data position | `StatefulDataLoader.state_dict()` | `torchdata`'s drop-in `DataLoader` replacement, which supports mid-epoch resume without replaying batches. It requires the same `num_workers` on load as on save |
| Random number generator state | `torch.get_rng_state()`, `torch.cuda.get_rng_state_all()`, `random.getstate()`, `numpy.random.get_state()` | Needed for a bit-comparable resume of dropout, augmentation, and sampling. It can be omitted where reproducibility does not matter |
| Averaged weights and metric state | Kept by the training script | Exponential moving averages, best-so-far metrics, early-stopping counters |

Store the run's configuration alongside the weights. A checkpoint saved without
its configuration cannot be identified later.

## Atomic Checkpoint Writes

An interruption can end a process while it is writing a checkpoint. Single-file
and sharded checkpoints are protected against this in different ways.

### Single-File Checkpoints

Write a single-file checkpoint to a temporary path, flush it, then rename it.
`os.replace` is atomic within one filesystem, so the visible path always holds
either the complete old checkpoint or the complete new one, never a truncated
file:

*An atomic save in Python*
```python
import os, torch

def save_atomic(state: dict, path: str) -> None:
    tmp = f"{path}.tmp"
    with open(tmp, "wb") as fh:
        torch.save(state, fh)
        fh.flush()
        os.fsync(fh.fileno())      # the data is durable before the rename
    os.replace(tmp, path)          # atomic, within one filesystem only
    dfd = os.open(os.path.dirname(path) or ".", os.O_RDONLY)
    try:
        os.fsync(dfd)              # and the rename itself is durable
    finally:
        os.close(dfd)
```

A checkpoint written directly to its final path and interrupted during the write
fails to load with `RuntimeError: unexpected EOF`.

### Sharded Checkpoints

A distributed checkpoint is a directory of per-rank shards, and no atomic rename
covers all of them at once. Complete the save, then publish it, in one of two
ways:

- Write into a scratch directory, and rename the directory once every rank has
  finished.
- Write an explicit `DONE` marker last, and have the resume path ignore any
  directory without one.

With `torch.distributed.checkpoint`, the `.metadata` file is written after the
shards, so its absence means that a directory is incomplete. Depend on an
explicit marker rather than on `.metadata`.

## Resuming

### Selecting the Checkpoint to Load

Load the newest complete checkpoint, which is not always the newest path. The
marker written by the save path distinguishes the two. See
[Atomic Checkpoint Writes](#atomic-checkpoint-writes). On any load error, fall
back to the previous checkpoint. That fallback is the reason for keeping more
than one checkpoint.

### Restoring State

Restore everything that was saved, in particular the scheduler and the data
position. A resume that restores only the weights is visible in the loss curve.
See [What a Resumable Checkpoint Contains](#what-a-resumable-checkpoint-contains)
for the components.

### Loading with `torch.load`

`torch.load` defaults to `weights_only=True` from PyTorch 2.6. A checkpoint
holding anything beyond plain tensors and containers needs those types
allowlisted through `torch.serialization.safe_globals`. Use
`torch.serialization.safe_globals` rather than `weights_only=False`, which
permits arbitrary code execution on load. Where only weights are needed,
`safetensors` avoids the issue. `safetensors` stores tensors only, so optimizer
state still goes through `torch.save`.

### Testing the Resume Path

Test the resume path deliberately:

1. Kill a run at a random step.
2. Restart it.
3. Check that the loss curve is continuous across the restart.

## Logging

An unattended job can be understood only from its logs, and a job with no log of
its own cannot be debugged after it ends. Output from `print` statements in a
background run goes nowhere that can be read.

### Redirecting Output

The simplest form of logging is a shell redirect:

```bash
python run.py all > log.txt 2>&1 &
```

`2>&1` is needed because `>` alone captures standard output, and tracebacks
arrive on standard error. Add `python -u` as well. Python buffers output to a
file, and without `-u` an interrupted job can lose its last several minutes of
log.

### The `logging` Module

The `logging` module timestamps every line, and a format string can record which
file and function produced it, which makes the log searchable:

```python
# randdiv.py
import logging
import numpy as np

logging.basicConfig(filename='log.txt',
                    filemode='a',
                    level=logging.INFO,
                    datefmt='%H:%M:%S',
                    format='%(asctime)s,%(msecs)d %(filename)s %(funcName)s %(levelname)s %(message)s')

def myfunc():
    a = np.random.randint(-5, 5)
    b = np.random.randint(-5, 5)
    if b == 0:
        logging.info('zero divisor skipped')
    else:
        return a / b

print([myfunc() for _ in range(100)])
```

A line in `log.txt` then reads
`23:37:11,815 randdiv.py myfunc INFO zero divisor skipped`, which records when it
happened and where it came from. `filemode='a'` appends, so a resumed run adds to
the existing log instead of erasing it.

### Logging Interruptions

Log four values for correlation with an interruption: wall-clock time, the epoch
or step, the path of the last checkpoint written, and whether a termination
warning was present. When a run ends unexpectedly, these values locate the
restart point and show whether the ending was announced.

## Logs That Outlive the Pod

`kubectl logs <pod-name>` reads from the pod, so it stops working once the pod
is deleted. That includes a pod that deletes itself at the end of a batch job,
and a preempted pod. Use it to inspect a pod that is running, not to keep a
record.

A file in a home directory persists after the pod is deleted. For unattended
work, redirect output into one:

*Run on the login node*
```bash
launch-scipy-ml.sh -W DSC40_FA26_001 -g 1 -l gpu-class=medium -B -- bash -c 'python -u ./train.py > run.log 2>&1'
```

`run.log` is then readable from the login node while the job is still running,
and after it is gone. See [Job Modes](job-modes-and-limits.md#job-modes) for
batch mode and [Watching a Running Job](watching-your-job.md) for monitoring a
job in progress.
