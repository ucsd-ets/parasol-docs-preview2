# Research on PARASOL

This page is for researchers on PARASOL (formerly DSMLP) who work without a lab
workspace. That includes graduate students, postdocs, undergraduate and staff
researchers, and faculty who have not yet established a group. It assumes you
can use a shell.

To set up a group, see [Setting Up a Research Lab](faculty-research-lab.md). For
coursework and capstones, see [Projects & Independent Study](student-project.md).

## What the Platform Is Suited To

Datahub sessions and research work run on the same cluster, PARASOL. Older pages
and articles may call it the Research Cluster.

### Suitable Work

The cluster suits interactive analysis, single-node GPU work at every GPU class
size, fine-tuning, long-running batch jobs, and the broad range of research
computing that does not need a supercomputer.

### Unsupported HPC Features

PARASOL is not a high-performance computing (HPC) system. It has no Slurm
scheduler and no MPI or multi-node support. The `sbatch`-style wrappers are a
compatibility layer rather than a scheduler; see
[Slurm Compatibility Wrappers](reference/coming-from-hpc.md#slurm-compatibility-wrappers).
If you know HPC, start with [Coming from HPC](reference/coming-from-hpc.md).
Work that needs these features belongs on another platform: see
[Beyond PARASOL](#beyond-parasol).

## Obtaining Access

Request access through
[Research IT](https://research-it.ucsd.edu/computing/index.html) or
[rcd-support@ucsd.edu](mailto:rcd-support@ucsd.edu). In your request, describe
the work, its approximate resource requirements, and the timeframe.

## The Working Environment

### Signing In

Connect with `ssh` to the login node using your Active Directory (AD)
credentials. Duo applies. The VPN is not required for `ssh`, only for reaching a
port inside a container. The browser route at
[datahub.ucsd.edu](https://datahub.ucsd.edu) is also available and is often the
quickest way to inspect something. See
[Connecting over SSH](access/the-login-node.md#connecting-over-ssh) and
[Access](access/README.md).

### The Login Node

The login node is for launching jobs and moving files, not for computation.
Every route onto the cluster from a terminal starts there. See
[What the Login Node Is For](access/the-login-node.md#what-the-login-node-is-for).

### Launching a Job

Launch a GPU job with a wrapper script, and name your workspace with `-W` on
every launch. If you have no lab workspace, use `-W RITS_RESEARCHER`, the
catch-all workspace that Research IT assigns researchers to:

```bash
launch-scipy-ml.sh -W RITS_RESEARCHER -c 8 -m 32 -g 1 -l gpu-class=large
```

Without `-W`, a GPU session is charged to the default workspace, not to yours.
`workspace --list` prints the workspaces you may use; see
[Listing Workspace IDs](workspaces-and-storage/what-a-workspace-is.md#listing-workspace-ids).

Bare `launch.sh` and the wrapper scripts start with different defaults; see
[Default Resources](running-jobs/launch-sh-reference.md#default-resources).
Limits apply per pod and per namespace, and larger allocations are available on
request. See [Resource Tiers](running-jobs/launch-sh-reference.md#resource-tiers)
and [Administrative Requests](reference/getting-help.md#administrative-requests).
See [Resource Requests and Limits](running-jobs/launch-sh-reference.md#resource-requests-and-limits)
for how the memory you request with `-m` relates to the amount guaranteed, and
the [`launch.sh` Reference](running-jobs/launch-sh-reference.md) for the rest of
the launcher.

### Storage

Your research home directory is substantially larger than a course home
directory, and is set up with your access. Shared space is also available, as
are optional mounts of external storage such as Universal Scale Storage from the
San Diego Supercomputer Center (SDSC). See
[Workspace and Personal Quotas](workspaces-and-storage/your-files-and-quotas.md#workspace-and-personal-quotas)
for the sizes,
[Mounting External Storage](workspaces-and-storage/your-files-and-quotas.md#mounting-external-storage)
for the mounts, and [Workspaces & Storage](workspaces-and-storage/README.md) for
storage in general.

### Software

The standard images cover most requirements. Where they do not, you can build a
custom image; deriving it from a standard image, not starting from nothing, is
the supported path. See [Environments](environments/README.md).

### Root Access

Containers run unprivileged, with no root or sudo access, so dependency
installation has to work within that constraint. See
[Root Access and System Packages](environments/customizing-your-environment.md#root-access-and-system-packages).

## Running Substantial Work

### Job Modes

| Mode | Use |
|---|---|
| Interactive | Exploration |
| Background (`-b`) | Work that must survive a disconnect |
| Batch (`-B`) | Unattended runs |

See [Job Modes](running-jobs/job-modes-and-limits.md#job-modes).

### Runtime Limit

A job runs for 6 hours by default. You can set up to 12 hours at launch. A
booking does not lift the limit. See
[The Runtime Limit](running-jobs/job-modes-and-limits.md#the-runtime-limit) and
[Reservation Length and Session Runtime](gpu-access/reservations.md#reservation-length-and-session-runtime).

### Checkpointing

Checkpoint long-running work. See
[Checkpointing & Logging Long Runs](running-jobs/checkpointing.md).

### Monitoring and Session Events

To watch a running job, see
[Watching a Running Job](running-jobs/watching-your-job.md).

The reservation system explains why a GPU session is waiting or was stopped in
events on the pod. `kubectl describe pod` shows them, and `kubectl get events`
shows them after the pod is gone. See
[Reservation Events](reference/reservation-events.md) for each one. Direct use of
Kubernetes is available to advanced users; see
[Direct Kubernetes Use and Session Events](running-jobs/kubernetes.md).

## Obtaining GPU Time

GPU time is metered in Service Units (SU), a usage credit for GPU time. You can
book GPU time ahead, or launch without a booking and hold a lease. See
[GPU Access](gpu-access/README.md).

### The Shared Research GPU Pool

`RITS_RESEARCHER`, labs that do not contribute hardware, and other research
workspaces draw on a campus-wide shared research GPU pool. If you have no lab
workspace, you draw on it through `RITS_RESEARCHER`. The pool provides a baseline
allocation, with occasional boosts when capacity frees up, most notably over the
summer, when instructional hardware would otherwise be idle. Service Unit
budgets divide the shared pool equitably among the researchers drawing on it.

### Choosing a GPU Class

Select the smallest GPU class the model fits within: a larger class is not
faster for a model that fits in a smaller one, and it is scarcer and more
expensive. Five classes are available. See
[GPU Classes](gpu-access/gpu-classes.md) for the classes and
[Workloads by GPU Class](gpu-access/workloads-by-gpu-class.md) for examples of
research work at each class, and the cards and slices behind it.

### Multi-Day Reservations

A research workspace starts with the same length cap as a course workspace.
Cluster administrators can raise it on your request, so that a multi-day
fine-tuning run can be booked against guaranteed hardware. Your own booking is
limited to 48 hours unless the workspace is in researcher mode, which lets a
member book past 48 hours, up to the workspace length cap. See
[Reservation Length Caps](gpu-access/reservations.md#reservation-length-caps)
and [Researcher Mode](gpu-access/reservations.md#researcher-mode).

### Borrowing

When a baseline allocation is exhausted, idle capacity may still be available
through borrowing. See
[Borrowing Beyond Quota](gpu-access/quotas-and-availability.md#borrowing-beyond-quota).

### Launching Without a Reservation

> [!WARNING]
> Launching a GPU session without a booking creates a lease and draws on your SU
> budget. A script that relaunches in a loop can exhaust a budget window
> quickly, and nothing intervenes.

A launch holds a lease of 1 hour by default. For longer, declare a runtime at
launch (see
[Declaring a Runtime](gpu-access/reservations.md#declaring-a-runtime)), or use
[Extend](gpu-access/reservations.md#extend) in the reservation app at
[reserve.dsmlp.ucsd.edu](https://reserve.dsmlp.ucsd.edu/). See
[On-Demand Lease Charges](gpu-access/service-units-and-budgets.md#on-demand-lease-charges).

### Budget Windows

Your research SU budget starts with the same size and weekly window as a course
budget, and either can be changed on your request. Check your balance under
[Remaining Balance](gpu-access/service-units-and-budgets.md#remaining-balance).
See
[Budget Windows & Cadences](gpu-access/service-units-and-budgets.md#budget-windows--cadences).

### Cancellations and Missed Windows

Releasing a booking at least 24 hours in advance costs nothing. A later
cancellation, or handing back the end of a session, keeps the time used and
usually part of the unused time. A missed booking is charged, and waivers are
available only in for-credit courses with a TA. See
[The Cancellation Penalty](gpu-access/service-units-and-budgets.md#the-cancellation-penalty).

### Off-Peak Hours

Off-peak discounts apply outside the peak evening hours, so work that can run at
midday or overnight costs less and waits less. See
[Peak & Off-Peak Hours](gpu-access/service-units-and-budgets.md#peak--off-peak-hours).

### Idle Culling

Idle culling stops a GPU session that stops using its GPU, on every GPU class
and for research sessions as for any other. See
[What Counts as Idle](gpu-access/what-ends-a-session.md#what-counts-as-idle).

## Data

### Moving Data

Browser upload suits small files. `scp`, `sftp`, `rsync`, `git`, and Globus
handle substantial volumes. See
[Moving & Sharing Data](workspaces-and-storage/moving-and-sharing-data.md).

### Sharing Data

To share data with collaborators, with a group, or publicly, see
[Inside the Workspace](workspaces-and-storage/moving-and-sharing-data.md#inside-the-workspace),
which also covers the permission model beneath it.

### Restricted and Licensed Datasets

Some data available on the cluster carries usage terms. See
[Restricted & Licensed Datasets](workspaces-and-storage/datasets.md#restricted--licensed-datasets).

### Data Classification

Policy prohibits highly sensitive data (P4), such as clinical records or
export-controlled material, on PARASOL. Legally or contractually protected data
(P3) may be permitted after IT Services (ITS) reviews a request. Send the
request through the channels under [Support](#support). See
[Data Classification](reference/policy.md#data-classification).

## Publishing & Reproducibility

### Reproducible Artifacts

To make a run reproducible, record the image tag, the code, and a checkpoint.
Files do not survive the end of access. See
[Building & Publishing a Custom Image](environments/building-a-custom-image.md).

### End of Access

> [!WARNING]
> Access ends, and files are unreachable once it does. Retrieve required files
> before access ends.

See
[Retrieving Work Before Access Ends](workspaces-and-storage/moving-and-sharing-data.md#retrieving-work-before-access-ends).

## Support

Support is routed by subject.

| Subject of the question | Contact |
|---|---|
| PARASOL or Datahub: the platform, images, launching, and research work on it | [parasol@ucsd.edu](mailto:parasol@ucsd.edu) |
| Universal Scale Storage, research allocations, or research questions, which Research IT also answers | Research IT, at [rcd-support@ucsd.edu](mailto:rcd-support@ucsd.edu) |
| Which platform is appropriate for a given body of work | [Research IT](https://research-it.ucsd.edu/computing/index.html) |

You can escalate an urgent or broadly scoped problem through the
[ITS Service Desk](https://support.ucsd.edu/); say plainly what is affected. See
[Response Targets](reference/getting-help.md#response-targets) and
[Getting Help](reference/getting-help.md).

## Beyond PARASOL

Work requiring tightly coupled multi-node computation, MPI, a batch scheduler, or
capacity at a scale the cluster does not carry belongs on another platform, such
as the Triton Shared Computing Cluster (TSCC) at the San Diego Supercomputer
Center.
[Research IT](https://research-it.ucsd.edu/computing/index.html) can connect
researchers with campus and national resources. A group that needs guaranteed
capacity of its own needs a lab workspace, which its principal investigator (PI)
sets up. See [Setting Up a Research Lab](faculty-research-lab.md).
