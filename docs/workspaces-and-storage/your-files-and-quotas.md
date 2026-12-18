# Directories, Quotas & Cleaning Up

Find where your files are in a session, check your storage quotas, and free
space when a full quota stops a session from starting. Files that seem to be
missing are usually intact in another directory. Data too large for a home
directory goes on external storage.

## Where Files Live

Which directory you see depends on whether you arrived by browser or by
terminal, and on the workspace.

| Directory | In the notebook file browser | Inside the container | Visible to |
|---|---|---|---|
| Workspace home | the top of the browser | `/home/<username>` | You |
| Shared workspace area | `/public` | `/home/<username>/public` | Everyone in the workspace |
| Personal area | `/private` | `/home/<username>/private` | You, in every workspace |
| Team area | `/teams` | `/home/<username>/teams/<team>` | Members of that team |

The workspace home, `public/`, and `teams/` draw on the workspace quota.
`private/` draws on a separate personal quota. See
[Workspace and Personal Quotas](#workspace-and-personal-quotas) for both pools.

## Workspace Home Directories

A home directory is specific to one workspace. A workspace is a course, a lab,
or a catch-all population. See
[What a Workspace Is and What It Controls](what-a-workspace-is.md). You have a
separate home directory in every workspace you belong to.

You therefore have several home directories. A notebook that seems to be missing
is usually in the home directory of another workspace, such as a different
course. See
[Belonging to Several Workspaces](what-a-workspace-is.md#belonging-to-several-workspaces)
for membership of more than one workspace, and
[Workspace and Personal Quotas](#workspace-and-personal-quotas) for home
directory sizes.

## The Shared Workspace Area

`public/` is readable by every member of the workspace. Course datasets,
starter notebooks, and reference material normally appear there.

In a course, the shared grader account holds write permission on `public/`, and
all other members have read access. Files an instructor or TA copies there
sometimes keep permissions that make them unreadable. See
[Inside the Workspace](moving-and-sharing-data.md#inside-the-workspace) for the
fix.

## The Personal Area

`private/` is the one directory that appears unchanged in every workspace you
start a session in. Its contents count against the personal quota rather
than against any course's quota. It holds tooling, credentials, notes, and
projects that extend beyond a single course.

## Team Directories

`teams/` holds data scoped to a group within a workspace, such as a project
team, a capstone group, or a subgroup within a lab. Course teams are created from Canvas group
sets. Membership changes take a few hours to reach the cluster.

### Mounting Team Data from the Command Line

From the command line, teams are mounted only when requested:

```bash
launch-scipy-ml.sh -W <WORKSPACE> -G list      # list the teams you belong to
launch-scipy-ml.sh -W <WORKSPACE> -G <teamid>  # launch with that team's data
```

> [!NOTE]
> `-G` is the group flag and `-g` is the GPU count. See
> [Team Selection](../running-jobs/launch-sh-reference.md#team-selection).

### Team Directory Names

Team directory names are generated, not chosen, and can contain spaces and
brackets. For example, a capstone team directory can be named
`dsc-180a---a14-[88137]`. Quote such a name in a `cd` command and in any path
written into a script.

## Filesystem Shared with the Login Node

The container a job runs in and the login node, `dsmlp-login`, mount the same
storage. A file written in one is visible in the other. A repository cloned on
the login node is present when the container starts, and output written inside
the container remains available to copy with `scp` after the job ends. No
staging or copy step is required.

### Starting Directory on the Login Node

On `dsmlp-login`, `~` is the personal area, the same directory that appears as
`private/` inside a container. A course home directory is in a different
location and does not appear in `~`. The `workspace` command locates it:

```bash
workspace --list           # list available workspaces and the path to each home
workspace -c <WORKSPACE>   # change to that workspace's home directory
```

The paths have the form `/dsmlp/workspaces-fs0*/<WORKSPACE>/home/<username>`.
Team files are under the same prefix, with `/teams` in place of `/home`. The
directory may not appear in a listing until you enter it with `cd`.

## Workspace and Personal Quotas

Storage draws on two separate quota pools. The state of one pool does not
indicate the state of the other.

| Pool | What counts against it |
|---|---|
| Workspace | The workspace home, plus `public/` and `teams/` |
| Personal | `private/`, in every workspace |

The personal quota belongs to you rather than to any course. It is 5 GB on an
instructional account and 100 GB on a research account.

Course home directories are 5 to 10 GB, toward the lower end for very large
classes. Research home directories are on the order of 100 GB, set when the
account is set up. Both values are set per workspace rather than per person. The
value that applies to you is the one the disk quota service reports. See
[Checking Usage](#checking-usage).

Storage above 1 TB is chargeable. Compute is not.

## Checking Usage

The disk quota service reports usage against quota and displays the workspace
ID that terminal commands need. It is reachable from a browser even when the
notebook does not start:

1. Go to [datahub.ucsd.edu/hub/spawn](https://datahub.ucsd.edu/hub/spawn).
2. Open the **Services** tab.
3. Choose **disk-quota-service**.

Once an environment is running, the same service is available from the
**Services** menu in the navigation bar.

In a terminal, `du` reports where the space is used:

```bash
du -h --max-depth 1
```

Run it in the workspace home first, then in the largest directory it reports.

You get a "disk quota exceeded" email from `datahub@ucsd.edu` when a quota is
full. A full quota can cause many nonspecific errors, so treat it as an early
suspect for any failure in the environment that has no clear cause.

## Common Causes of a Full Quota

### Jupyter Trash

Deleting a file in the Jupyter interface moves it to `.local/share/Trash`,
where it continues to count against the quota. Trash is purged automatically
after 7 days. To reclaim the space sooner:

1. Open a terminal.
2. Change to `.local/share/Trash` with `cd`.
3. Delete the files there with `rm`.

### `.vscode-server`

Remote editing installs a server into `.vscode-server` in the home directory.
The directory grows past 1 GB, a substantial fraction of a course-sized quota,
and does not appear in the file browser. See
[Remote Editor Setup](../access/remote-editor-setup.md) for remote editing.

### Packages in `.local`

Every `pip install` run without a virtual environment installs into `.local` in
the home directory, and the packages remain there across sessions. A broken
package there can also stop the environment from starting. See
[Customizing an Environment](../environments/customizing-your-environment.md)
for package installation.

### Personal Copies of Shared Datasets

A personal copy of a shared dataset counts against the quota. Large inputs
belong in the workspace's `public/` area or under `/datasets`, where every
member reads them in place. See
[Where Shared Data Lives](datasets.md#where-shared-data-lives).

## Recovering from a Full Quota

> [!WARNING]
> A full quota can prevent the environment from starting, which also removes
> the file browser you would otherwise use to clear it.

You can then remove files from the login node:

```bash
ssh <user>@dsmlp-login.ucsd.edu
workspace --list             # find the workspace ID and its path
workspace -c <WORKSPACE>     # change to that workspace's home
du -h --max-depth 1          # find what is large
rm <files>                   # remove it
```

On the login node, `~` is the personal area, not a course home. Removing files
there frees space in the personal pool and has no effect on a full workspace
pool. Once usage drops below the quota, environments start normally again. See
[What the Login Node Is For](../access/the-login-node.md#what-the-login-node-is-for)
for the login node.

## Asking for More Space

| Requester | Route |
|---|---|
| Students in a course | The instructor or TA, who asks for it on the course's existing IT Services (ITS) Service Desk ticket |
| Independent study and project users | A ticket submitted directly. See [Administrative Requests](../reference/getting-help.md#administrative-requests) |
| Research accounts | Research IT, at [rcd-support@ucsd.edu](mailto:rcd-support@ucsd.edu). Temporary increases are possible where the need is bounded |
| Group and team space | [parasol@ucsd.edu](mailto:parasol@ucsd.edu) |

Before requesting an increase, confirm that the space is in use. Empty the Trash
and remove any personal copy of a shared dataset. See
[Common Causes of a Full Quota](#common-causes-of-a-full-quota).

## Storage Outside the Quota Pools

`/datasets` is a shared, staged directory tree, present in containers and on the
login node. It holds common corpora and course-specific data. It counts against
neither quota and is not writable by members. Data is placed there on request.
See [Datasets](datasets.md).

## Mounting External Storage

Home directories are sized for code and working files. Larger data goes on
storage hosted elsewhere and mounted into the workspace's containers, rather
than into a larger home directory.

**External storage** is storage the cluster does not own, attached to a
workspace so that it appears as an ordinary directory to jobs running there.
Universal Scale Storage from the San Diego Supercomputer Center (SDSC) is the
usual example. Other shares are handled the same way.

External storage is a research and lab arrangement. A course's data belongs in
the workspace's shared area or in `/datasets`.

### Universal Scale Storage

Two access paths are documented for Universal Scale Storage shares:

| From | Path |
|---|---|
| `sftp` to the login node, when uploading | `/uss/<sharename>` |
| A shell after logging in | `/dsmlp/teams` |

Licensed corpora are sometimes staged on the same storage and mounted
read-only. The Nielsen subscription datasets are an example. See
[Restricted & Licensed Datasets](datasets.md#restricted--licensed-datasets).

### When Data Belongs on External Storage

Above a certain volume, data belongs on external storage and is mounted rather
than copied. You do not set this boundary. State the expected volume and its
growth rate in your request, and the reply says what fits where. See
[Requesting External Storage](#requesting-external-storage).

### Requesting External Storage

Research IT sets up and mounts external storage. Send requests to
[rcd-support@ucsd.edu](mailto:rcd-support@ucsd.edu), which is also the address
for research work and for Universal Scale Storage generally. Include in your
request:

- What the data is, and any licensing or classification that applies to it. See
  [Restricted & Licensed Datasets](datasets.md#restricted--licensed-datasets).
- How much data exists now, and how fast it grows.
- Which workspace should see it, and which members of that workspace need to
  write as opposed to read.
- Whether it already exists on a campus or SDSC service, or is to be acquired.

If your question is which platform to use rather than how to set up storage on
this one, Research IT advises on where the work belongs.

## Cloud Storage and Backups

### Campus and Commercial Cloud Storage

Campus and commercial cloud storage are not mounted into containers. Google
Drive, OneDrive, and commercial object storage under the University's billing
arrangements can hold data, but a job reaches them by transfer, not by mount. See
[Moving & Sharing Data](moving-and-sharing-data.md) for transfer methods.

### Backups

A mount is not a backup, and neither is a home directory. Keep the authoritative
copy of anything irreplaceable on storage whose backup terms are known.
