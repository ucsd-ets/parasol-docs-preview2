# Projects & Independent Study

This page is for your work on PARASOL (formerly DSMLP) and Datahub outside a
scheduled course. It assumes you can use a shell. Access through an enrolled
course is separate and follows different rules: see [Using Datahub in a
Course](student-in-a-course.md).

## Eligibility & Requesting Access

Your project needs a faculty sponsor. Project access covers this work outside a
scheduled course:

- Designated independent study courses: 198/199, 293/298/299
- Independent thesis or dissertation research
- State-supported capstone projects
- Campus-sponsored co-curricular activities, such as projects, workshops,
  clubs, and teams
- Non-credit personal projects

If you are in a participating major or program, exploration without a sponsor or
a defined project belongs in [Open Learning](open-learning.md).

The programs in
[Self-Supporting Programs](reference/policy.md#self-supporting-programs) are
eligible, subject to the cost recovery set out there.

For non-students, and for research that is not for credit, [Research
IT](https://research-it.ucsd.edu/computing/index.html) can help connect faculty,
staff, and student researchers with compute platforms. For individual research
on the cluster, go to [Research on PARASOL](individual-researcher.md).

### Submitting a Request

Request access through the
[Independent Study Request](https://go.ucsd.edu/2wc5gH0) form. In your request,
name the faculty sponsor and state what you will run, the resources you need,
and for how long. Access is set up faster when the request describes a concrete
workload than when it describes the work in general terms.

Setting up your access takes up to 5 business days from your request. See
[Independent Study, Capstones & Special Projects](access/when-access-starts-and-ends.md#independent-study-capstones--special-projects).

## How Project Access Differs from Course Access

A project gets most of what a course gets, by the same mechanics. Project access
differs in priority, support, duration, and environment configuration.

### Priority Relative to Coursework

Instruction has priority. In peak weeks, weeks 6 to 10 of a quarter and finals
week, and at major assignment deadlines, coursework is served ahead of project
work. Demand is generally lower during the day than in the evening. See
[Peak GPU Demand](reference/policy.md#peak-gpu-demand).

### Support Tier

You have no instructor or TA as a first tier of support. Send support questions
directly to the IT Services (ITS) Service Desk, whose staff have no prior
knowledge of your project. Project issues may take longer to answer than issues
in a course. See
[Individual User Issues](reference/getting-help.md#individual-user-issues), and
[Support](#support) for the contacts.

### Duration of Access

Project access runs for a defined period instead of an instructional term.
Submit an extension request before access lapses, not afterwards. See
[When Access Starts & Ends](access/when-access-starts-and-ends.md).

### Environment Configuration

Nobody configures an environment for you, and there is no course menu. A course
receives an image selected and tested by its instructor. A project receives the
standard images, which ITS builds, and whatever is built on them. The project
decides what runs and how. See [Environments](environments/README.md).

## Getting Set Up

1. Sign in at [datahub.ucsd.edu](https://datahub.ucsd.edu) for the browser
   route, or `ssh` to the login node for a terminal. Duo applies, and the VPN is
   not required for either route. See
   [Connecting over SSH](access/the-login-node.md#connecting-over-ssh).
2. Find your project workspace. Project access is set up as its own workspace,
   with its own home directory, separate from any course you are enrolled in.
   From a terminal, name it with `-W` on every launch, even if it is your only
   workspace. Without `-W`, a GPU session is charged to the default workspace,
   not to the project. See
   [Naming a Workspace on the Command Line](workspaces-and-storage/what-a-workspace-is.md#naming-a-workspace-on-the-command-line)
   and
   [Belonging to Several Workspaces](workspaces-and-storage/what-a-workspace-is.md#belonging-to-several-workspaces).
3. Launch a container with `launch-scipy-ml.sh` for the GPU-capable image, or
   `launch-datascience.sh` for the CPU image. See
   [Running Jobs](running-jobs/README.md).
4. Place large inputs in shared or external storage, not in a copy of your own.
   Your project home directory is not large. See
   [Workspaces & Storage](workspaces-and-storage/README.md).

The login node is for launching jobs and moving files, not for running work. See
[What the Login Node Is For](access/the-login-node.md#what-the-login-node-is-for).

## Doing the Work

Project work uses the same procedures as course work. If you work from a
terminal, start with [Working from the Command
Line](working-from-the-command-line.md).

See [`launch.sh` Reference](running-jobs/launch-sh-reference.md) for launch
options, [Job Modes](running-jobs/job-modes-and-limits.md#job-modes) for
background and batch jobs,
[Slurm Compatibility Wrappers](reference/coming-from-hpc.md#slurm-compatibility-wrappers)
for Slurm commands, [Remote Editor Setup](access/remote-editor-setup.md) for
VS Code, and [Moving & Sharing Data](workspaces-and-storage/moving-and-sharing-data.md)
and [Inside the Workspace](workspaces-and-storage/moving-and-sharing-data.md#inside-the-workspace)
for moving and sharing files.

### Service Unit Budget

> [!WARNING]
> Launching an eligible GPU session draws on the project's Service Unit (SU)
> budget, regardless of whether you use the reservation app. A Service Unit is a
> usage credit for GPU time. See
> [On-Demand Lease Charges](gpu-access/service-units-and-budgets.md#on-demand-lease-charges).

No TA is watching your budget. Check your balance under
[Remaining Balance](gpu-access/service-units-and-budgets.md#remaining-balance).

### Idle GPU Sessions

A GPU session that stops using its GPU is stopped by idle culling. See
[What Counts as Idle](gpu-access/what-ends-a-session.md#what-counts-as-idle).

### Missed Reservations

A missed booking is charged. See [The Claim Window](gpu-access/reservations.md#the-claim-window)
and [The Cancellation Penalty](gpu-access/service-units-and-budgets.md#the-cancellation-penalty).
Canceling at least 24 hours ahead costs nothing; a later cancellation keeps part
of the cost.

### Reservation Events

The reservation system explains why a GPU session is waiting or was stopped in
events on the pod. `kubectl describe pod` shows them, `kubectl get events` shows
them after the pod is gone, and Datahub shows them while a session starts. See
[Reservation Events](reference/reservation-events.md) for each one.

### Checkpointing

Checkpoint long-running work. See
[Checkpointing & Logging Long Runs](running-jobs/checkpointing.md).

## Troubleshooting

These symptoms are common in project work.

| Symptom | Documented in |
|---|---|
| `OOMKilled` | [Resource Requests and Limits](running-jobs/launch-sh-reference.md#resource-requests-and-limits) |
| `DeadlineExceeded` | [The Runtime Limit](running-jobs/job-modes-and-limits.md#the-runtime-limit) |
| `Pending`, with a `FailedScheduling` event | Normal while the reservation system decides; the reason is in the reservation event beside it. See [Missing or Misspelled Class Label](gpu-access/gpu-classes.md#missing-or-misspelled-class-label) |
| The session ended unexpectedly | [What Counts as Idle](gpu-access/what-ends-a-session.md#what-counts-as-idle), or [End of a Reservation Window](gpu-access/what-ends-a-session.md#end-of-a-reservation-window) |
| Reservation-related events in a pod | [Reservation Events](reference/reservation-events.md) |

See [Error Messages](reference/error-messages.md) for what a message means.

## Outgrowing Project Access

Your work has outgrown project access when it:

- Needs capacity beyond what a project allocation carries
- Has become a lab's work rather than one person's
- Needs multi-day reservations
- Needs storage measured in terabytes

| Situation | Route |
|---|---|
| Independent work on an ongoing basis | [Research on PARASOL](individual-researcher.md) |
| Setting up a group | A principal investigator (PI) sets up a lab workspace. See [Setting Up a Research Lab](faculty-research-lab.md). |
| Work beyond this cluster | [Research IT](https://research-it.ucsd.edu/computing/index.html) can discuss other platforms. |

## Policy

Policy prohibits highly sensitive data (P4), such as clinical records or
export-controlled material, on PARASOL. Legally or contractually protected data
(P3) may be permitted after ITS reviews a request. Send the request through the
channels under [Support](#support). See
[Data Classification](reference/policy.md#data-classification).

## Support

Send questions and tickets to [parasol@ucsd.edu](mailto:parasol@ucsd.edu) or the
[Service Desk](https://support.ucsd.edu/). Include what you ran, the full error,
and the workspace name. See
[Contents of a Support Ticket](reference/getting-help.md#contents-of-a-support-ticket)
and [Getting Help](reference/getting-help.md).
