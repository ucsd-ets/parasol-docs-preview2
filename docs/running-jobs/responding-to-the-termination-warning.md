# Responding to the Termination Warning

Read the warning a GPU session receives before it is stopped, and respond to it.
Start with [Checkpointing & Logging Long Runs](checkpointing.md) if the run
cannot yet resume from a checkpoint.

| At a glance | |
|---|---|
| Usual warning notice | About 15 minutes, with no minimum |
| Warning file | `/etc/podinfo/annotations` |
| Grace period | 600 seconds, for pods started by `launch.sh` |

## The Termination Warning

The reservation controller marks a session it may need to stop before stopping
it. The mark is a set of annotations written onto the pod. It appears only while
the session is at risk: a booking is coming due for capacity the session is
holding, or the class has less than its headroom free, and the session is one of
the candidates that could supply it. Every candidate is marked, not only the
sessions that will be stopped. See
[Preemption](../gpu-access/what-ends-a-session.md#preemption).

### Warning Timings

| Timing | Value |
|---|---|
| How far ahead the controller looks | Bookings starting in the next 30 minutes |
| Earliest stop for a booking | 15 minutes before the booking starts, or the end of the session's guarantee if that is later |
| Usual notice | About 15 minutes. There is no minimum: a booking made at the last minute gives less |
| Earliest stop for headroom | 15 minutes after the warning |
| Delay before the container can read a warning | About 2 minutes |

### The Runtime Guarantee

A session inside its runtime guarantee is never stopped, however short of
capacity the cluster is. The mark can still appear during the guarantee, when
the booking that needs the capacity starts after the guarantee ends. The warning
then states that the reclaim is queued for the moment the guarantee ends. A
warning of this kind arrives while the guarantee is still running, which leaves
the most time to checkpoint.

A job is not stopped at `guaranteed-until`. It keeps running until another
reservation needs the capacity, so exiting at the guarantee gives up run time
that remains available. From `guaranteed-until` onward, the job can be stopped
on notice it does not control. Shorten the checkpoint interval at that point. See
[End of a Reservation Window](../gpu-access/what-ends-a-session.md#end-of-a-reservation-window)
for the end of a guaranteed window.

### Warning Annotations

The reservation controller's annotations carry the `galends/` prefix. Four are
relevant to a long-running job:

| Annotation | Value | What it says |
|---|---|---|
| `galends/guaranteed-until` | UTC instant, `YYYY-MM-DDTHH:MM:SSZ` | The end of the protected period. It can move **later** while the session runs, when an abutting follow-on window is booked |
| `galends/termination-warning-at` | UTC instant, same format | The **earliest** moment the session could be stopped. Never earlier than `guaranteed-until`. Present only while the session is at risk |
| `galends/termination-warning-risk` | Decimal between 0 and 1, two places, such as `0.33` | The share of the candidates that has to be stopped. `1.00` means all of them |
| `galends/termination-warning-message` | A sentence | The same thing in prose, in Pacific time, naming the cause: a reservation starting at a given time, or GPUs kept free for on-demand jobs. Written to be displayed as it stands, and not to be parsed |

The message takes one of two forms:

*A reservation starting at a given time*
```text
At risk of preemption: this pod is at or nearing the end of its GPU runtime guarantee and may be terminated as early as 2026-09-23 11:45:00 PDT to free GPUs for a reservation starting at 2026-09-23 12:00:00 PDT (risk 0.50). Extend or re-book the reservation to retain capacity.
```

*GPUs kept free for on-demand jobs*
```text
At risk of preemption: this pod is at or nearing the end of its GPU runtime guarantee and may be terminated as early as 2026-09-23 11:45:00 PDT to keep GPUs free for on-demand jobs (risk 1.00). Extend or re-book the reservation to retain capacity.
```

`termination-warning-at` is the earliest possible stop, not a scheduled one. The
shortfall it was computed from may be gone before that moment arrives, in which
case nothing happens and the annotations are removed. Treat the moment as the
start of a period in which the session may be stopped at any time, not as a
countdown to a certain stop.

### Best-Effort Annotations

Every annotation is optional and best-effort. Any of them can be absent at any
moment. The controller removes the three warning annotations once the risk has
passed, usually within a few minutes. A `termination-warning-at` in the past, on
a session that is still running, means the session can be stopped at any
moment. The controller does not read any of the annotations back to decide
anything. Each decision is recomputed from live reservation state. Treat every
annotation as optional, ignore a value that does not parse, and re-read values
rather than caching them at startup.

### Canceling a Pending Termination

**Extend** in the reservation app, if it is granted, cancels a pending
termination at any point until the pod is deleted: the session moves onto a new
booking and is guaranteed again. Extend can be refused when the GPUs are needed
for a booking that follows. The controller re-checks every session's live
guarantee before it selects any session to stop, so an Extend recorded before
the selection always takes precedence. See
[Extend](../gpu-access/reservations.md#extend).

A new booking that starts exactly when the current guarantee ends, for the same
class, number of GPUs, and workspace, also cancels it. A booking with a gap
protects the session only once it opens, which can be after the stop. See
[Back-to-Back Bookings](../gpu-access/what-ends-a-session.md#back-to-back-bookings).

## Reading the Warning From Inside a Container

Every pod on PARASOL (formerly DSMLP) carries its annotations in the file
`/etc/podinfo/annotations`. The cluster's admission controller adds the
downward-API volume that holds the file to each pod it admits, whether the pod
was started by `launch.sh`, by Datahub, from a hand-written manifest, or by a
Job or Deployment. The kubelet refreshes the file as the values change.

Do not add a volume at `/etc/podinfo` to a hand-written manifest. A second mount
at the same path can cause the pod to be refused.

The file carries every annotation the session has, including the reservation
behind it, its GPU class, and when it was admitted. Each annotation is on its
own line as `key="value"`. The value is quoted, and any quote or backslash
inside it is escaped:

*List the warning annotations*
```console
$ grep '^galends/termination-warning' /etc/podinfo/annotations
galends/termination-warning-at="2026-08-21T17:30:16Z"
galends/termination-warning-risk="0.33"
```

One value can be read with `sed`:

```bash
sed -n 's|^galends/termination-warning-at="\(.*\)"$|\1|p' /etc/podinfo/annotations
```

### Absent Annotations

An annotation that is not set has no line in the file. The file itself exists
from the pod's first second, and the three warning annotations are absent while
the session is not at risk. Test for a warning by looking for the annotation's
line, not for the file.

> [!WARNING]
> A test on the file itself, such as `-f` or `-e`, is true from the pod's first
> second. A loop guarded on the file exits immediately on every run, and does
> so silently.

### Downward-API Environment Variables

Downward-API environment variables are not suitable for these annotations. An
environment variable is resolved once when the container starts, and the
annotations are written after that, some of them changing during the run. Only
the volume is refreshed.

### Refresh Delay

The kubelet updates the file on its own sync loop, which adds to the
controller's own cadence. The warning reaches the container some time into the
notice period, not at its start: usually about 2 minutes after the controller
writes it.

Polling every 15 to 30 seconds is sufficient. To watch the file with `inotify`,
watch the directory rather than the file, because the file is swapped
atomically behind a symlink.

### Idle Culler Annotations

The idle culler publishes its own status in the same way.
`dsmlp/idle-gpu-status` and `dsmlp/idle-gpu-cull-deadline` are annotations on
the same pod, and appear in the same `annotations` file. A job whose GPU is
unused between phases can be culled on the culler's own timetable,
independently of any reservation. See
[What Counts as Idle](../gpu-access/what-ends-a-session.md#what-counts-as-idle)
for idle culling.

## Acting on the Warning

### Batch Jobs Processed in Units

A batch job that processes work in units, such as shards, epochs, or sweeps,
usually needs only to stop starting new units. Check for the warning between
units, never inside one:

```bash
ANNOTATIONS=${ANNOTATIONS:-/etc/podinfo/annotations}

# Prints the value of galends/<name>, or nothing when the annotation is absent.
# The file exists from the start, so test for the line, never for the file.
annotation() { sed -n "s|^galends/$1=\"\(.*\)\"\$|\1|p" "$ANNOTATIONS"; }
warned() { [[ -n "$(annotation termination-warning-at)" ]]; }

for shard in "${SHARDS[@]}"; do
    if warned; then
        annotation termination-warning-message >&2   # escapes left as written
        printf 'stopped before %s; rerun to pick up the rest\n' "$shard" >&2
        exit 75                 # EX_TEMPFAIL, for whatever submitted the job
    fi
    process_shard "$shard"      # each shard commits its own output
done
```

Re-read the file on every pass through the loop, and do not store the result. A
warning can be withdrawn when the window is extended, the incoming booking never
claims its capacity, or the session is re-linked to another reservation. The
annotation's line then disappears from the file. A job that stored the first
warning it saw would stop for a warning that had already been withdrawn. A job
that is to continue rather than hand back its remaining units can make the same
test and log the result instead of acting on it.

### Training Loops

A training loop checkpoints at a step boundary, not from a signal handler. A save
during the backward pass captures inconsistent state, and under distributed
training a save is a collective operation that every rank has to enter in the
same iteration:

*Read the warning and guarantee annotations*
```python
import ast
from datetime import datetime, timezone
from pathlib import Path

ANNOTATIONS = Path("/etc/podinfo/annotations")

def _read(name):
    """The value of galends/<name>, or None when the annotation is absent."""
    try:
        lines = ANNOTATIONS.read_text().splitlines()
    except OSError:
        return None
    prefix = f"galends/{name}="
    for line in lines:
        if line.startswith(prefix):
            try:
                return ast.literal_eval(line[len(prefix):]) or None
            except (ValueError, SyntaxError):
                return None
    return None

def _instant(name):
    raw = _read(name)
    try:
        return datetime.fromisoformat(raw) if raw else None
    except ValueError:
        return None            # anything unparseable is ignored, not raised on

def stop_expected(lead_seconds):
    """True when a stop is close enough that a checkpoint should be written."""
    now = datetime.now(timezone.utc)
    for key in ("termination-warning-at", "guaranteed-until"):
        instant = _instant(key)
        if instant is not None and (instant - now).total_seconds() <= lead_seconds:
            return True
    return False
```

`save_atomic` is the function from
[Atomic Checkpoint Writes](checkpointing.md#atomic-checkpoint-writes).

*Checkpoint at a step boundary*
```python
warned = False

for step, batch in enumerate(loader, start=resume_step):
    train_step(batch)

    urgent = stop_expected(lead_seconds=2 * CHECKPOINT_SECONDS + 60)
    if dist.is_initialized():
        urgent = any_rank(urgent)          # OR-reduced across ranks

    if step % CHECKPOINT_EVERY == 0 or (urgent and not warned):
        save_atomic(state(step), CHECKPOINT_PATH)
    warned = urgent                        # re-arms if the warning is withdrawn
```

The loop depends on four elements:

- `lead_seconds` is derived from the measured cost of a checkpoint, not guessed.
  A save that starts too late to finish produces no usable checkpoint.
- `any_rank` makes the ranks agree. Each pod carries its own annotations, so in
  a multi-pod job only some members may be marked. Losing any one member ends
  the job, and a collective save that only some ranks enter deadlocks. The flag
  is OR-reduced across ranks and acted on as an aggregate.
- `warned` debounces the urgent save. Tracking the current value, rather than
  latching the first warning, makes the urgent save fire once per warning
  episode, and again if the warning clears and returns.
- `guaranteed-until` is a cue in its own right. Past `guaranteed-until` a
  session is preemptible, and a session that enters that state with an hour-old
  checkpoint can lose an hour of work.

### Stopping Voluntarily

For a batch job, stopping voluntarily is a legitimate response and usually the
better one. Checkpointing, exiting cleanly, and letting a submission system
resubmit the job hands back the capacity the incoming booking needs, chooses the
stopping point, and avoids depending on the grace period. For an interactive
session, checkpointing and continuing is usually the better response. The risk
figure is not a certainty, the warning is frequently withdrawn, and a notebook
that checkpoints and continues is usually still running afterwards.

### The Risk Figure

`termination-warning-risk` is a band, not a probability. It describes the share
of the candidate sessions that has to be stopped, on the assumption that the
choice among them is arbitrary. Where selection follows a policy instead, the
number is only an indication. Use it in coarse thresholds, such as "possible"
and "likely". Where checkpoints are cheap, save on any warning and disregard the
risk figure.

### The Grace Period

A preempted or evicted pod is deleted in the ordinary way: `SIGTERM`, then a
grace period, then a forced stop. Pods started by `launch.sh` have a grace
period of 600 seconds, or 10 minutes. A `SIGTERM` handler that saves a
checkpoint is a useful fallback where the save finishes well within that time,
and it is the only chance to save before an eviction, which has no warning. The
grace period begins only after the decision to stop the pod has been made, so
for a preemption the warning comes earlier. Checkpoint on the warning first.

## Checkpoint Frequency

### The Young/Daly Interval

The Young/Daly interval is `sqrt(2 · C · MTBF)`, where `C` is the wall-clock
cost of one checkpoint and `MTBF` is the mean time between interruptions. It
balances saving so often that the saves dominate the run against saving so
rarely that each interruption costs hours.

### Interval from Checkpoint Cost

Under a reservation system that announces its interruptions, the interval can be
set from `C` alone. A common target is checkpoint overhead below about 5% of step
time, which for a synchronous save means an interval of roughly `20 × C`. That
interval covers interruptions that are not announced, such as a node failure, an
out-of-memory kill, or a collective that times out. Announced interruptions are
covered by the warning in
[The Termination Warning](#the-termination-warning). A checkpoint written on the
warning limits the loss to one step rather than one interval.

Measure `C` once on the storage the checkpoint is actually written to, and log
the value. Assumed values of `C` are consistently optimistic.

### Asynchronous Checkpoints

Where `C` is large, use asynchronous checkpointing before lengthening the
interval. `torch.distributed.checkpoint` offers `dcp.async_save`, which stages
tensors into CPU buffers and writes them from a background thread while training
continues. Training then blocks only for the copy into host memory, not for the
write.

Asynchronous saves have two costs:

- Host memory on the order of one checkpoint per rank.
- Only one save may be outstanding at a time. Wait on the previous future before
  issuing the next, or the memory use multiplies.

> [!WARNING]
> An asynchronous save that was never flushed is not a checkpoint. Wait on the
> outstanding future before exiting on a preemption.

## Checkpointing by Job Shape

| Job | Checkpoint size | Handling |
|---|---|---|
| A LoRA or other adapter fine-tune | Tens of MB (the adapter only) | A save takes seconds, so it can be written often and on any warning. Resuming still needs the optimizer, scheduler, and step count alongside the adapter. The base model is referenced by name rather than copied into the checkpoint |
| A full fine-tune on one node | Model, plus 2 to 3× that in optimizer state | Saved from one rank where the replicas are identical. The termination warning is of most value in this case |
| From-scratch or large-model training across nodes | Hundreds of GB, sharded | `torch.distributed.checkpoint` handles sharded model and optimizer state together. Asynchronous saves suit the periodic schedule. On a warning, one synchronous save at a step boundary is more reliable than an asynchronous save that may not be flushed |
| A run spanning several reservations | Any | Design the run for restart rather than continuity. A run that resumes cleanly from disk can be scheduled across several windows and interrupted between them at almost no cost |
| Inference or a service pod | Nothing to checkpoint | Use the warning to drain the pod: stop accepting work, finish work in flight, and exit |
