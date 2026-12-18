# Getting Help

Find out whom to contact about PARASOL (formerly DSMLP) or Datahub, what to
include in a ticket, and how to ask for a change you cannot make yourself, such
as more disk space or a larger GPU class. If you are a student in a course,
start with your instructor or TA.

## Support Tiers

Students in a course contact their instructor or TA first. Course staff are the
first tier of support for course matters: an assignment, a package the course
needs, an environment that does not contain what the syllabus specifies, or a
missing roster entry. Course staff hold the course's own support ticket with IT
Services (ITS) and can see the course and its roster.

Platform problems go directly to ITS, whoever reports them. Platform problems
include an inability to sign in at all, a service that is down, and behavior
that differs from the documentation.

Researchers, lab members, and students working in Open Learning have no
instructor tier for that work and use the contacts in
[Support Contacts](#support-contacts) directly.

## Support Contacts

| Question | Contact |
|---|---|
| A course a student is enrolled in | The instructor or TA, first |
| PARASOL or Datahub itself: access, images, launching, quotas, GPUs, and research work | [parasol@ucsd.edu](mailto:parasol@ucsd.edu) |
| Universal Scale Storage | Research IT, at [rcd-support@ucsd.edu](mailto:rcd-support@ucsd.edu) |
| Questions about research work, which Research IT also answers | Research IT, at [rcd-support@ucsd.edu](mailto:rcd-support@ucsd.edu) |
| An outage, or anything to be tracked as a ticket | The [ITS Service Desk](https://support.ucsd.edu/) |
| Which platform is appropriate for a research project | [Research IT](https://research-it.ucsd.edu/computing/index.html) |
| An in-depth conversation, for an instructor, TA, or Technical Point of Contact (TPOC) | [1:1 Consultation](https://ucsd-datahub.youcanbook.me/) |

### Email and the Service Desk

Email to [parasol@ucsd.edu](mailto:parasol@ucsd.edu) and a ticket through the
Service Desk reach the same staff. Email to that address opens a case, and the
Service Desk web form submits to the same queue. Use either route. The web form
is better suited to screenshots and long pastes.

### Platform Selection

Research IT is the first contact for the question of whether a research project
belongs on PARASOL. Research IT can compare a project against the other
platforms the campus runs, including capabilities PARASOL does not have, such as
a full batch scheduler, MPI, and multi-node work, and against the platforms a
principal investigator's (PI's) group already uses. Highly resource-intensive
work may suit San Diego Supercomputer Center (SDSC) systems such as the Triton
Shared Computing Cluster (TSCC).

See [Coming from HPC](coming-from-hpc.md) for how PARASOL compares with an HPC
cluster.

## Contents of a Support Ticket

Include these items in a ticket, so that ITS can act on it without further
questions.

| Item | Detail |
|---|---|
| The course or workspace | By name or ID, for example COGS 108. The disk-quota-service page displays the ID. |
| The system | `datahub.ucsd.edu` in a browser, or `dsmlp-login` at a terminal |
| The environment or container | The one selected, for example `scipy-ml-notebook` |
| The exact command | If there was one, copied rather than described |
| The exact error | Copied rather than described, with a screenshot |
| The time | Approximately when it happened, and whether it happens every time |

### Command-Line Details

For a problem at the command line, also include the node and the pod. The
launch output names the node the pod was assigned to, for example
`INFO pod assigned to node: its-dsmlp-n04.ucsd.edu`, and `kubectl get pods`
gives the pod ID and its status.

See [Error Messages](error-messages.md) for what a message means.

### Incidents Affecting More Than One Person

In a report of an incident that affects more than one person, state its scope
in the first line. ITS prioritizes effort by the number of courses and students
affected and by the overall impact on instruction. A first line such as "none of
my 200 students can start a notebook, and the midterm is Thursday" distinguishes
a broad incident from an individual report such as "my notebook will not start".

## Response Targets

### Individual User Issues

ITS aims to resolve an individual issue within 1 to 2 business days. The
target applies to students in a course, researchers, and instructors, and to
the requests in [Administrative Requests](#administrative-requests).

A problem report from Open Learning, or from an independent study or project
user whose access came through the Independent Study Request form, may take up
to 5 days to answer.

### Instructor Incident Tier

For instructors only, an incident affecting multiple courses, many users, or a
critical point in the quarter such as an exam carries a target response time of
30 minutes from first contact to the Service Desk and a target resolution time
of 8 hours, during business hours. The tier exists for instruction. An
instructor or TA reaches it by reporting a broad incident. Marking a ticket
urgent does not reach it, and a student whose whole class is affected reaches it
by telling the instructor.

### Escalation Outside Business Hours

You can ask the Service Desk to escalate an urgent problem outside business
hours, and the Service Desk determines how it is routed. Response outside
business hours is best effort, and instruction comes first. During critical
periods of the term, ITS aims for the same 30-minute response to an instructor's
incident.

## 1:1 Consultation

1:1 Consultation appointments connect instructors, TAs, and TPOCs with ITS
technical staff for real-time guidance. See
[Support & Technical Consultation](../instructor-or-ta.md#support--technical-consultation).

## Administrative Requests

None of the requests in this section has a self-service control. You have no
form, slider, or setting in the interface for any of them; each is an
administrative action taken by someone else.

| Request | Granted by | Information to include |
|---|---|---|
| More disk space | Cluster administrators, by ticket. In a course, the instructor or TA asks for it on the course's existing ticket. | The workspace ID, the current disk-quota-service reading, what is taking the space, and what has already been cleared |
| A resource tier above the default. See [Resource Tiers](../running-jobs/launch-sh-reference.md#resource-tiers) | Cluster administrators, by ticket to [parasol@ucsd.edu](mailto:parasol@ucsd.edu) | What the work is, the CPU and memory it needs and why, whether it is one container or several at once, and how long it is needed for |
| A GPU class the workspace was not granted | Cluster administrators. A request from an instructor or PI carries more weight than one from a member. | The workspace, the class needed, the model or dataset whose memory footprint requires it, and the dates it matters on |
| More Service Units | Cluster administrators set budgets. A workspace manager may request a change but cannot edit a budget. | The workspace, what the work is, the date by which it must be done, and what the budget has already been spent on |
| A waived cancellation penalty | The instructor or TA, in a for-credit course with a TA, at cancellation or afterwards. Other workspaces have no waivers. A waiver clears the member's share; only an administrator clears a group pool's share. | Which booking, and what happened |
| A longer reservation than the workspace permits | Cluster administrators, by ticket to [parasol@ucsd.edu](mailto:parasol@ucsd.edu). They alone set the workspace length cap; a course's cap is usually changed at the instructor's request | The length needed, why the work cannot be split into shorter windows, and how it checkpoints |

### Cancellation Penalty Waivers

In a for-credit course with a TA, a cancellation penalty waiver needs no ticket.
The instructor or TA grants it on the **Group Reservations** page of the
reservation app, without ITS involvement. Other workspaces have no waivers.

See [The Cancellation Penalty](../gpu-access/service-units-and-budgets.md#the-cancellation-penalty)
for how the penalty works.

### Booking on a Member's Behalf

A booking a workspace manager makes on a member's behalf is charged to the
member's budget. It is not a way around a spent budget: it can leave the member
over budget, which blocks their own bookings and on-demand leases until the
window renews. When a member has run out of Service Units before a deadline,
request more by ticket.

See [Service Units & Budgets](../gpu-access/service-units-and-budgets.md) for how
budgets work.

## Writing an Administrative Request

In an administrative request, name the workspace, describe the work, state the
deadline and time window, and list what has already been tried.

### Naming the Workspace

Almost every limit in [Administrative Requests](#administrative-requests)
belongs to a workspace rather than to an individual. A request that does not
name a workspace cannot be acted on. The disk-quota-service page displays the
workspace ID, and `workspace --list` on the login node prints every workspace your
account belongs to.

See [Naming a Workspace on the Command Line](../workspaces-and-storage/what-a-workspace-is.md#naming-a-workspace-on-the-command-line)
for how to name a workspace.

### Describing the Work

One sentence describing the work is sufficient. "Fine-tuning a 7B model for a
CSE 251 project" indicates the GPU class, the approximate memory, and the
approximate duration.

### Deadline and Time Window

A request bounded in time is easier to approve than an open-ended one. Quotas
are date-aware: cluster administrators can raise a course's share for the span
of a project deadline and let it revert automatically. A request for "32 CPU for
the week of the 9th" is therefore stronger than a request for "32 CPU".

### Checks Before Requesting

For a disk quota, state that the Jupyter Trash is empty and that you hold no personal
copy of a shared dataset. For a GPU class, state that a smaller class
does not fit. These two checks resolve a large share of requests without a
ticket.

## Workspace Managers and Cluster Administrators

The **workspace manager** is the instructor or TA in a course, the PI in a lab,
and Research IT or a designated lab manager in a project workspace. A manager
may view the group's reservations, book on a member's behalf, and cancel
members' bookings, among other actions. In a for-credit course with a TA, the
instructor or TA may also waive a cancellation charge. A manager cannot edit
Service Unit budgets, group limits, or the workspace length cap, regardless of
seniority.

**Cluster administrators** hold all other administrative controls and are
reached by ticket.

See [Managing a Group](managing-a-group.md) for what each tier can do.

## Other Administrative Requests

The requests in this table also have no self-service path.

| Request | Reference |
|---|---|
| A run longer than 12 hours | [Runs Longer Than 12 Hours](../running-jobs/job-modes-and-limits.md#runs-longer-than-12-hours) |
| A dataset staged for a course or lab | [Asking for a Dataset to Be Staged](../workspaces-and-storage/datasets.md#asking-for-a-dataset-to-be-staged) |
| An external filesystem mounted | [Mounting External Storage](../workspaces-and-storage/your-files-and-quotas.md#mounting-external-storage) |
| A raised group quota, or one raised for a deadline week | [Requesting a Quota Increase](../gpu-access/quotas-and-availability.md#requesting-a-quota-increase) |
| Access extended for an individual beyond the standard end of access | [Extending Access for an Individual](../access/when-access-starts-and-ends.md#extending-access-for-an-individual) |
| Course files archived rather than purged | [Archiving on Request](../access/when-access-starts-and-ends.md#archiving-on-request) |
| An image pinned so a course does not move mid-term | [Pinning a Workspace](../environments/standard-images.md#pinning-a-workspace) |
| A P3 dataset reviewed | [Data Classification](policy.md#data-classification) |

## Expected Behaviors Reported as Faults

Several of the most frequently reported behaviors are the system working as
designed.

| Observed behavior | Cause | Reference |
|---|---|---|
| A GPU session ended while unattended, with no error | Idle culling | [What Counts as Idle](../gpu-access/what-ends-a-session.md#what-counts-as-idle) |
| `DeadlineExceeded` | The runtime limit | [The Runtime Limit](../running-jobs/job-modes-and-limits.md#the-runtime-limit) |
| `sudo` refused | Containers run unprivileged | [Root Access and System Packages](../environments/customizing-your-environment.md#root-access-and-system-packages) |
| A past course no longer appears | Course access ended on schedule | [One Additional Quarter](../access/when-access-starts-and-ends.md#one-additional-quarter) |
| No capacity available at a deadline | Contention | [When the Cluster Is Full](../gpu-access/quotas-and-availability.md#when-the-cluster-is-full) |

A quota increase, a GPU class, or a longer reservation window is an
administrative request rather than a fault report. These requests have no
self-service path. See [Administrative Requests](#administrative-requests).
