# PARASOL & Datahub Documentation

This is the documentation set for PARASOL (formerly DSMLP) and its Datahub web
interface. PARASOL is UC San Diego's Platform for Applied Research, Analytics,
Science and Open Learning. Find out what PARASOL offers, the limits that apply to
all work on it, and which page to start from.

## PARASOL and Datahub

PARASOL and Datahub provide students, instructors and researchers with Jupyter,
RStudio and other computational resources, for scheduled classes, formal
independent study, student projects and research.
You reach PARASOL through Datahub in a browser, or through the login node from
a terminal.
PARASOL was formerly DSMLP, and research work on it was formerly called the
Research Cluster. Older pages and articles use both names. See
[From DSMLP to PARASOL](reference/from-dsmlp-to-parasol.md).

**PARASOL** is the cluster that runs Datahub sessions, and it is also reachable
from a terminal. **Datahub** is its web interface, at
[datahub.ucsd.edu](https://datahub.ucsd.edu). PARASOL and Datahub are a single
service, and the same files are present in both.

PARASOL is used in courses ranging from introductory Data Science lectures to
graduate-level applied machine learning, and in curricula in Biology, Music,
Social Sciences, and Public Health. In the 2025-26 academic year, PARASOL hosted
more than 140 classes, 75 instructors, and 18,000 student enrollments, and more
than 500 campus researchers.

## Where to Begin

Each audience has its own starting page.

| Audience | Starting page | Assumes |
|---|---|---|
| A student enrolled in a course that uses Datahub | [Using Datahub in a Course](student-in-a-course.md) | A web browser and nothing else |
| A student in such a course, where the course needs SSH, `launch.sh`, batch jobs, VS Code, or a GPU class the course menu does not offer | [Working from the Command Line](working-from-the-command-line.md) | A terminal and `ssh` |
| Teaching or assisting with a course | [Teaching with PARASOL and Datahub](instructor-or-ta.md) | A browser; a shell for course-specific customization |
| A student in a participating major or program, working outside a course workspace or a sponsored project | [Open Learning](open-learning.md) | A web browser |
| Undertaking a personal project, independent study, capstone, or club or team project | [Projects & Independent Study](student-project.md) | Familiarity with a shell |
| A graduate student, postdoc, undergraduate, or staff researcher working without a lab workspace | [Research on PARASOL](individual-researcher.md) | Familiarity with a shell |
| Faculty arranging access for a research group | [Setting Up a Research Lab](faculty-research-lab.md) | Faculty standing; some steps are done by IT Services (ITS) and Research IT |

Coursework, Open Learning, and a personal project are separate workspaces, with
different eligibility, different resources, and different access lifetimes. For
coursework, see [Using Datahub in a Course](student-in-a-course.md) and
[Working from the Command Line](working-from-the-command-line.md). For work
outside a course in a participating major or program, see
[Open Learning](open-learning.md). For a personal project, see
[Projects & Independent Study](student-project.md).

## Technical Documentation

Technical detail that applies to more than one audience is organized by subject
area. The audience pages link to it.

| Subject | Covers |
|---|---|
| [Access](access/README.md) | Datahub in the browser, the login node, remote editor setup, sign-in and session problems, and when access starts and ends |
| [Workspaces & Storage](workspaces-and-storage/README.md) | Workspaces and what they control, directories and quotas, moving and sharing data, and datasets |
| [Running Jobs](running-jobs/README.md) | `launch.sh` options, job modes and the runtime limit, monitoring a running job, checkpointing and logging, and direct Kubernetes use |
| [GPU Access](gpu-access/README.md) | GPU classes and the work each suits, GPU hardware and CUDA, reservations, Service Units and budgets, quotas and availability, and the causes of a session ending |
| [Environments](environments/README.md) | Standard images and pinning, customizing an environment, and building a custom image |
| [Grading](grading/README.md) | Grading tools and interfaces, the nbgrader workflow through Canvas import, and common grading failures |
| [Reference](reference/README.md) | Error messages, support routing, the glossary, HPC vocabulary, group management, policy, and software |

## Workspaces

Every user belongs to one or more **workspaces**: one per course, one per lab, or
one general catch-all population. A workspace anchors all cluster configuration:
rosters, storage, container images, GPU access, and storage and GPU quotas. See
[What a Workspace Is and What It Controls](workspaces-and-storage/what-a-workspace-is.md).

You can belong to several workspaces at once, for example as a TA for one
course, a student in another, and a member of a lab. You choose the workspace to
work in at every launch, and you have a home directory in each. See
[Belonging to Several Workspaces](workspaces-and-storage/what-a-workspace-is.md#belonging-to-several-workspaces)
and [Workspaces & Storage](workspaces-and-storage/README.md) for the section's
pages.

## Standard Features

### Job Environment

Every job, in the browser or from a terminal, runs in a container whose size and
image come from your workspace and from what you ask for at launch. A course
session in the browser typically begins at 2 CPU cores and 4GB RAM. See
[The Browser Session](access/datahub-in-the-browser.md#the-browser-session).
Upper limits are based on class size, demand, and capacity.

### GPUs

GPUs are organized into five classes by size rather than by hardware model.
Each workspace is given access to one or more classes, matching its anticipated
work. See [GPU Class Sizes](gpu-access/gpu-classes.md#gpu-class-sizes) for the
classes and [Workloads by GPU Class](gpu-access/workloads-by-gpu-class.md) for
examples of the work each class suits.

### Storage

You have a per-user, per-workspace home directory; a shared area readable by
everyone in the workspace; and a per-user, cluster-wide private area available
in every workspace. Optional mounts of external storage are available. See
[Where Files Live](workspaces-and-storage/your-files-and-quotas.md#where-files-live)
for the directories,
[Workspace and Personal Quotas](workspaces-and-storage/your-files-and-quotas.md#workspace-and-personal-quotas)
for the quotas for course and research home directories, and
[Mounting External Storage](workspaces-and-storage/your-files-and-quotas.md#mounting-external-storage)
for the mounts.

### Standard Software Images

Curated images cover the widely used Python, R, and Julia data analysis stacks.
They include a CUDA/GPU-enabled image with TensorFlow and PyTorch, and an
RStudio image. Courses and labs may further customize or pin their own images.
See [Standard Images, Tags, and Pinning](environments/standard-images.md) for the
images.

### Ways to Work

Work is done in a browser, at a terminal over SSH, or in a desktop editor such
as VS Code connected to a cluster container. See [Access](access/README.md) for
each route.

## GPU Reservations

A reservation system manages access to GPUs. A booking, made in the reservation
app at [reserve.dsmlp.ucsd.edu](https://reserve.dsmlp.ucsd.edu/), holds capacity
for a specific window, and sessions launched into that window start ahead of
sessions that have no booking. Ad-hoc, on-demand use without a booking is also
supported. Reservations, per-group quotas, and Service Unit budgets are the
mechanisms that manage contention for GPUs. See
[Reservations](gpu-access/reservations.md) for booking and
[GPU Access](gpu-access/README.md) for the section.

> [!WARNING]
> An on-demand launch draws on the Service Unit budget as a booking does,
> and launching an eligible session authorizes that spend. See
> [On-Demand Lease Charges](gpu-access/service-units-and-budgets.md#on-demand-lease-charges).

## Platform Constraints

### Root Access

Containers run unprivileged, under your own UID, with no root or sudo inside the
container. See
[Root Access and System Packages](environments/customizing-your-environment.md#root-access-and-system-packages).
`sudo apt-get install` fails by design. This needs no ticket.

### Computation on the Login Node

The login node is for launching jobs and moving files, and running computation
on it is prohibited. See
[What the Login Node Is For](access/the-login-node.md#what-the-login-node-is-for).

### Idle GPU Sessions

An idle GPU session still holds its GPU, and idle culling stops the session once
it has been idle long enough. See
[What Counts as Idle](gpu-access/what-ends-a-session.md#what-counts-as-idle).

## Support

Questions and feedback go to the contact for the topic.

| Topic | Contact |
|---|---|
| A course a student is enrolled in | The instructor or TA, first |
| PARASOL or Datahub itself, including research work, and feedback on this documentation | [parasol@ucsd.edu](mailto:parasol@ucsd.edu), or the [ITS Service Desk](https://support.ucsd.edu/) |
| Universal Scale Storage, and research questions (Research IT also answers these) | Research IT, at [rcd-support@ucsd.edu](mailto:rcd-support@ucsd.edu) |
| Which platform is appropriate for a research project | [Research IT](https://research-it.ucsd.edu/computing/index.html) |
| 1:1 Consultation, for instructors, TAs, and Technical Points of Contact (TPOCs) | [ucsd-datahub.youcanbook.me](https://ucsd-datahub.youcanbook.me/) |

Urgent or broadly scoped problems may be escalated through the ITS Service
Desk. Say in the ticket what is affected and how many people. See
[Incidents Affecting More Than One Person](reference/getting-help.md#incidents-affecting-more-than-one-person)
for escalation,
[Response Targets](reference/getting-help.md#response-targets) for ITS response
targets,
[Support & Technical Consultation](instructor-or-ta.md#support--technical-consultation)
for the terms of 1:1 Consultation, and
[Getting Help](reference/getting-help.md) for all support routes.

## Policy

These are the main conditions of use. See [Policy](reference/policy.md) for all
of them.

- Highly sensitive data (P4), such as clinical records or export-controlled
  information, must not be used on PARASOL or Datahub, and legally or
  contractually protected information (P3) may be permitted after review. See
  [Data Classification](reference/policy.md#data-classification).
- PARASOL and Datahub system resources are shared among all courses and research
  groups, and demand, in particular for GPUs, may exceed capacity in peak weeks,
  weeks 6 to 10 of a quarter and finals week, or at assignment deadlines. See
  [Use of Shared Resources](reference/policy.md#use-of-shared-resources).
- Datahub may be unavailable during scheduled maintenance for time-sensitive
  updates or security patches. Quarterly maintenance ends every running job. See
  [Scheduled Maintenance](reference/policy.md#scheduled-maintenance) for the
  schedule.
- Do not use PARASOL and Datahub to host externally available services or
  applications, except as coursework or projects need. See [Hosting
  Externally Available
  Services](reference/policy.md#hosting-externally-available-services) and
  [Availability and
  Reliability](reference/policy.md#availability-and-reliability).
- The campus-wide IT policy on acceptable use applies to PARASOL and Datahub.
  See [Appropriate Use](reference/policy.md#appropriate-use).
