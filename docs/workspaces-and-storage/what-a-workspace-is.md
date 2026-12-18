# What a Workspace Is and What It Controls

You belong to one or more **workspaces**: one per course, one per lab, or one
catch-all population such as "Campus Researcher". A workspace anchors the
roster, the storage, the container images on offer, the GPU classes that may be
requested, and the quotas and budgets its members draw against.

## What One Workspace Covers

| Workspace | Covers |
|---|---|
| Course | The whole course: its lecture timeslots and the discussion sections associated with them |
| Lab or research | A research group |
| Open Learning | The students in the majors and programs that offer it, for work outside a course or project. See [Open Learning](../open-learning.md) |
| Catch-all | A population that has no course or lab of its own. Research IT assigns researchers without a lab to the catch-all workspace `RITS_RESEARCHER` |

A course is not split across several workspaces, and a discussion section does
not have a workspace of its own. Access that only some students in a course
need, such as a mentor's dataset for one section or a project group's shared
files, is given through teams inside the single course workspace. See
[Sections, Teams and Group Data](#sections-teams-and-group-data).

## What the Workspace Controls

| Resource | How the workspace governs it |
|---|---|
| Roster | Course rosters auto-populate from the Triton Student System (TSS, formerly TritonLink) and Canvas. Research IT curates lab and research workspace rosters by hand. An Open Learning workspace's roster follows major and program records in TSS. See [Open Learning](../access/when-access-starts-and-ends.md#open-learning). |
| Storage | Home directories are per-user and per-workspace. The workspace also holds its shared `public/` area and any `teams/` directories. See [Workspace and Personal Quotas](your-files-and-quotas.md#workspace-and-personal-quotas) for home directory quotas. |
| Container images | Each workspace defines one or more environments, each an image plus CPU, RAM, and GPU quantities, and members pick one from a menu. For example, a course might offer a CPU-only environment for most of the quarter and a 1-GPU environment for its projects. |
| GPU class access | Each workspace is granted access to one or more [GPU Classes](../gpu-access/gpu-classes.md) matching the work it was set up for. A request for a class the workspace was not granted is refused. |
| Quotas and budgets | Group quotas cap how much of each GPU class the workspace can hold at once. Per-workspace Service Unit (SU) budgets, a usage credit for GPU time, divide that capacity between its members, and renew weekly by default. |

The resources in this table stop at the workspace boundary. The `private/`
directory is the exception: it is per-user and cluster-wide, and it appears in
every workspace you belong to. See
[Where Files Live](your-files-and-quotas.md#where-files-live) for directory
scopes.

## Setting Up a Workspace

Course workspaces are set up from a course request; see
[Course Timeline](../instructor-or-ta.md#course-timeline) for the submission
deadline. A quarterly survey asks instructors and TAs about assignment scope, GPU
sizes, and deadlines. From the answers, IT Services (ITS) sets up the workspace,
its Datahub environments, and its GPU class access before the quarter starts. See
[Instructors, TAs & Course Staff](../access/when-access-starts-and-ends.md#instructors-tas--course-staff)
for the course staff timeline.

Research IT curates lab and research workspaces by hand rather than generating
them from a roster.

### Image Pinning

A workspace may **pin** a container image. Pinning keeps an image update from
changing the workspace's environment mid-quarter. See
[Pinning a Workspace](../environments/standard-images.md#pinning-a-workspace)
for the request.

## Who Manages a Workspace

A workspace's **members** are its students or lab members. Its **workspace
managers** are its instructors and TAs, or its principal investigator (PI). In a
project workspace, the manager is Research IT or a designated lab manager. A
workspace manager may view the group calendar and book on a member's behalf. In a
for-credit course with a TA, the instructor or TA may also waive a cancellation
charge. A workspace manager cannot edit Service Unit budgets or group limits, but
may request a change by ticket to
[parasol@ucsd.edu](mailto:parasol@ucsd.edu). See
[Managing a Group](../reference/managing-a-group.md) for the privilege tiers.

## Belonging to Several Workspaces

You can belong to several workspaces at once, for example as a TA in one course,
a student in another, and a member of a lab. Each workspace is a separate context
with its own files. See
[Per-Workspace Home Directories](#per-workspace-home-directories).

You choose the workspace a session runs in at every launch. In the browser, you
choose it from the environment list
([Choosing a Workspace in the Browser](#choosing-a-workspace-in-the-browser)).
On the command line, you name it with `-W`
([Naming a Workspace on the Command Line](#naming-a-workspace-on-the-command-line)).

## Per-Workspace Home Directories

Home directories are per-user and per-workspace. A file saved while working in
one course is not visible from another course's environment or from a lab
environment.

Two locations follow you across every workspace:

- `private/` is per-user and cluster-wide. It appears in every workspace you
  belong to, and it draws on the personal quota rather than the
  workspace's. A file needed in every environment belongs in `private/`.
- The login-node home directory is personal and is not a course home. Files
  placed there by `scp` are not in a course home until they are moved.

`public/` and `teams/` belong to the workspace and count against its quota. See
[Where Files Live](your-files-and-quotas.md#where-files-live) for directory
locations and quotas.

## Choosing a Workspace in the Browser

Signing in at `datahub.ucsd.edu` leads to a page listing the environments you
are entitled to, each named for the course it belongs to. A course that is not
listed may be waiting on an enrollment change that has not reached Datahub yet.
See [Missing Workspaces](#missing-workspaces).

### Courses with Several Environments

Some courses offer more than one environment, commonly a CPU-only environment
for ordinary work and a GPU environment for projects. Which environment to use is
a course decision. Ask the instructor or TA which one to use.

### Datahub Session Limit

You can run one Datahub session at a time, and starting another means stopping
the first. Shell, VS Code, and batch jobs are not subject to this
limit, in this workspace or another
([Concurrent Datahub Sessions](../access/datahub-in-the-browser.md#concurrent-datahub-sessions)).

## Naming a Workspace on the Command Line

From the login node, name the workspace with `-W`:

```bash
launch-scipy-ml.sh -W <workspace-id>
```

### Launching Without `-W`

A launch without `-W` names no workspace. The session starts in the personal
home directory, with no workspace files mounted. A GPU session is charged to
`ORG_ON_DEMAND`, the default workspace, and never claims a booking. See
[The Default Workspace](../gpu-access/reservations.md#the-default-workspace).

### Listing Workspace IDs

The available IDs come from the listing command:

```bash
workspace --list
```

The listing prints each workspace you belong to alongside the full path to its
home directory inside that workspace. The listing may include courses
that have ended. The disk-quota-service page under **Services** on
`datahub.ucsd.edu` also displays the ID.

### Workspace IDs and Paths

Do not construct a workspace ID or a workspace path by hand. Both are printed by
`workspace --list`. Workspace filesystem paths are not predictable from the
workspace name, they differ between workspaces, and a workspace directory may be
invisible until you enter it with `cd`.

Older articles show worked examples with an ID built from a subject code, a
term, and a section suffix. Those examples illustrate the flag and are not a
method for deriving an ID.

## Sections, Teams and Group Data

Section-specific and group-specific files in a course workspace are handled
within that workspace by teams:

```bash
launch-scipy-ml.sh -W <workspace-id> -G list
launch-scipy-ml.sh -W <workspace-id> -G <teamid>
```

`-G list` prints the teams you belong to. `-G <teamid>` launches with that team's
data visible under `teams/`. See
[Team Directories](your-files-and-quotas.md#team-directories) for the `teams/`
directory.

> [!NOTE]
> `-g` is the GPU count and `-G` is the group flag: `-g 1` asks for one GPU, and
> `-G 1` is read as a team ID
> ([Resource and GPU Selection Flags](../running-jobs/launch-sh-reference.md#resource-and-gpu-selection-flags)).

## Missing Workspaces

### Pending Roster Updates

A course that does not appear may still be waiting on a roster update. An
enrolled course that is missing is expected until the roster timing in
[Students Enrolled in a Course](../access/when-access-starts-and-ends.md#students-enrolled-in-a-course)
has passed. Auditors and observers are not on the TSS roster and are added
through Canvas by the instructor or TA.

### Ended Courses

A course that has disappeared, rather than never appeared, has most likely
reached the end of its retention period. See
[One Additional Quarter](../access/when-access-starts-and-ends.md#one-additional-quarter),
and
[Retrieving Work Before Access Ends](moving-and-sharing-data.md#retrieving-work-before-access-ends)
for copying work out.
