# Watching a Running Job

Check whether a running job is using the CPU, memory, and GPU it requested,
whether a detached job is still going, and what an `OOMKilled` status means.
When you finish, list and stop the sessions you still have running.

| At a glance | |
|---|---|
| CPU and memory | `htop`, inside the container |
| GPU | `nvidia-smi`, inside the container |
| Detached jobs | `kubectl get pods` |

## Monitoring from the Browser

The standard images in
[Standard Images, Tags, and Pinning](../environments/standard-images.md) display
CPU, memory, and GPU use for the running container in the Jupyter
interface. The display is along the top of the interface; its exact position
varies with the layout.

The display does not show whether code is running on the GPU. A container with a
GPU attached shows the GPU as attached regardless of whether any process is
using it.
See [Checking GPU Utilization](#checking-gpu-utilization) for the check.

## Monitoring from a Shell Inside the Container

Open a terminal in the Jupyter interface, or enter a running pod from the login
node with `kubesh <pod-id>`, and run:

```bash
htop        # CPU and memory, live
nvidia-smi  # the GPU: model, memory in use, and the processes using it
```

`htop` reports the pod's own figures, not the cluster's. Compare them with the
resources you requested at launch. See
[`launch.sh` Reference](launch-sh-reference.md) for the options.

Do not run `htop` or `nvidia-smi` on the login node, and do not leave a
monitoring loop running there. The login node is for launching jobs and moving
files, and `htop` run there reports the login node, not the container in which
the job runs. See
[What the Login Node Is For](../access/the-login-node.md#what-the-login-node-is-for).

## Checking GPU Utilization

Run these commands inside the container:

```bash
python -c "import torch; print(torch.cuda.get_device_name(0));"
nvidia-smi
```

Use the `python` command to diagnose a "no device found" message. That message
more often means an environment problem than a scheduling one. For example, the
`rstudio-notebook` image derives from the CPU image and cannot see a GPU. See
[Standard Images](../environments/standard-images.md#standard-images) for the
images, [GPU Classes](../gpu-access/gpu-classes.md) for requesting a GPU, and
[PyTorch GPU Detection](../reference/error-messages.md#pytorch-gpu-detection)
for the usual causes of a missing device.

`nvidia-smi` reports the GPU model, its memory, and the processes using it. Run
it again partway through a job. If the memory in use has not changed and no
process is listed against the GPU, the job is training on the CPU.

### Idle Culling and Monitoring

Idle culling stops a GPU session that is no longer using its GPU. Attaching to
a pod, tailing a log, or leaving `nvidia-smi` running does not exempt a session
from idle culling. See
[What Counts as Idle](../gpu-access/what-ends-a-session.md#what-counts-as-idle)
for the criteria.

## Memory Limits and `OOMKilled`

The `OOMKilled` (out of memory) status means the container reached its memory
limit, not that the code threw an error. It appears in the status column of
`kubectl get pods`. It is the most common way a long job ends without a
traceback. See [Error Messages](../reference/error-messages.md) for the usual
cause.

Request memory at launch with `-m`. See
[Resource Requests and Limits](launch-sh-reference.md#resource-requests-and-limits)
for how that value sets the memory request and limit, and why an identical job
can succeed on one run and be killed on another.

Memory use changes over the course of a run. An `htop` reading taken in the
first minutes of a run says little about a data loader whose memory grows over
several hours.

## TensorBoard & Other Dashboards

A dashboard runs as a server inside the container and is reached from a local
machine over an SSH tunnel. TensorBoard is the usual case. Any other service
that serves a web page is reached the same way.

1. **Start the server in the container**
   From a JupyterLab terminal or a `kubesh` shell:

    ```bash
    tensorboard --logdir <log directory> --bind_all --port <port>
    ```

2. **Open a tunnel to it**
   From a second terminal on the local machine:

    ```bash
    ssh -N -L localhost:<port>:127.0.0.1:<port> <user>@dsmlp-login.ucsd.edu
    ```

3. **Open the dashboard**
   Open `localhost:<port>` in a browser.

A working tunnel prints nothing. A silent terminal means the tunnel is working,
not hung. Keep the tunnel's terminal open for as long as you need the dashboard.
`Ctrl+C` closes the tunnel. See
[Reaching a Notebook or a Service](../access/the-login-node.md#reaching-a-notebook-or-a-service)
for the tunnel forms.

Some courses distribute a wrapper script that starts TensorBoard on a course log
directory. These scripts are course-specific, and their paths change every
term. Such a script performs the same three steps.

### Closing the Tunnel and the Container

Closing a tunnel does not stop the container. Stopping the container does not
close the tunnel. At the end of a session:

<!-- steps: short -->

1. **Stop the session**
   Use **File → Hub Control Panel → Stop My Server** or
   `kubectl delete pod <pod-id>`.
2. **Close the tunnel**
   Press `Ctrl+C` in the terminal that runs the tunnel.

Logging out does not stop the session. See
[Stopping a Session](../access/datahub-in-the-browser.md#stopping-a-session).

## Checking On a Detached Job

Exiting a background pod does not stop the work running inside it. The work
continues after the session that started it has ended. See
[Job Modes](job-modes-and-limits.md#job-modes).

| To find out | Run |
|---|---|
| Which pods exist, and their status | `kubectl get pods` |
| What a batch job printed | `kubectl logs <pod-id>` |
| What is happening inside a background pod | `kubesh <pod-id>`, then `htop` or `nvidia-smi` |
| Which started processes are still running | `ps` inside the pod |

Checkpoint long runs. Idle culling, the runtime limit, and the end of a
reservation window each end sessions regardless of the code running in them. See
[Checkpointing & Logging Long Runs](checkpointing.md) for how.

### Logging an Unattended Run

Write the output of an unattended run to a file. Redirecting output, as in
`python run.py all > log.txt &`, records it without timestamps. Python's
`logging` module timestamps each line and names the file and function it came
from, so a failure during a run of several hours can be placed in time.

See [Direct Kubernetes Use and Session Events](kubernetes.md) for `kubectl` and
the events a pod shows.

## Listing and Stopping Sessions

These commands and controls list and stop your sessions:

| Task | Command or control |
|---|---|
| List your pods | `kubectl get pods`, from a terminal |
| Stop a pod | `kubectl delete pod <pod-id>`, from a terminal |
| Stop a browser session | **File → Hub Control Panel → Stop My Server** |

> [!WARNING]
> Logging out or closing a laptop does not stop a session, and closing VS Code
> does not release a pod.

See [Stopping a Session](../access/datahub-in-the-browser.md#stopping-a-session)
for stopping a browser session.

A GPU session spends Service Units while it runs, regardless of whether it is
doing any work. Idle culling eventually stops a GPU session that is no longer using its
GPU, and the session is charged until it stops. See
[On-Demand Lease Charges](../gpu-access/service-units-and-budgets.md#on-demand-lease-charges)
for the charge,
[What Ends a Session](../gpu-access/what-ends-a-session.md) for what stops a
session, and
[Remaining Balance](../gpu-access/service-units-and-budgets.md#remaining-balance)
for your balance.

You can have several jobs running at once, so `kubectl get pods` can list more
than one pod. Resource limits apply to the total across them. See
[Running Several Jobs at Once](job-modes-and-limits.md#running-several-jobs-at-once).
