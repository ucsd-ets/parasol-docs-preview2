# Datahub in the Browser

[datahub.ucsd.edu](https://datahub.ucsd.edu) provides you with browser-based access
to course environments. You need a browser, your UCSD campus credentials, and Duo;
no local installation or command-line experience is needed.

## Signing In

1. Open [datahub.ucsd.edu](https://datahub.ucsd.edu).
2. Sign in through **UCSD single sign-on**, with campus credentials.
3. Approve the Duo prompt.

Datahub uses the standard campus sign-on, the same one used by other UCSD
services. Nothing Datahub-specific is entered at sign-in. If you cannot get past
the campus sign-in page, the problem is your campus credentials, not Datahub, and
the [IT Services (ITS) Service Desk](https://support.ucsd.edu/) handles it.

The login node, reached over `ssh`, asks for your Active Directory username
without `@ucsd.edu`; it does not accept the full address. See
[Connecting over SSH](the-login-node.md#connecting-over-ssh).

## Selecting a Course & Environment

After sign-in, Datahub lists the courses available to you and, within a course,
the environments configured for it.

![The Select Your Notebook Environment page. Two options are listed, each naming a course, its instructor and its term, with the image and its size below, 2 CPU and 8G RAM. A Launch Environment button sits below the list.](../images/datahub-spawn-menu.png)

### Course List

Each Datahub course appears separately and holds its own files. Students and
instructors enrolled in more than one course select among them in this list. See
[Belonging to Several Workspaces](../workspaces-and-storage/what-a-workspace-is.md#belonging-to-several-workspaces)
for membership in more than one workspace.

### Environment Menu

The course instructor sets the options in the environment menu. The menu
commonly holds one CPU option, and a GPU option in courses that use GPUs. Only
the instructor can add environments to the menu. See
[What a Workspace Is and What It Controls](../workspaces-and-storage/what-a-workspace-is.md)
for the settings a course workspace controls.

### Startup Time

An environment often starts in a few seconds. If its image is new or rarely
used, the image must first be copied to the node, which can take a few minutes,
and an image that must come from off campus can take longer. A start also takes
longer while the cluster is busy. See
[Slow Image Download](sign-in-and-session-problems.md#slow-image-download) for
image delays and
[The Status Page](../gpu-access/quotas-and-availability.md#the-status-page) for
the live state of the cluster.

## The Browser Session

By default, a browser session starts with 2 CPU cores and 4 GB of RAM. This is
the course spawn configuration, set per course, and a course can configure
more. The environment menu shows each option's size. The command-line launch
scripts have their own, different defaults. See
[Working from the Command Line](../working-from-the-command-line.md).

A session provides JupyterLab, with notebooks, a file browser, a text editor,
and a terminal. Files persist between sessions. See
[Customizing an Environment](../environments/customizing-your-environment.md)
for installing software within an environment and the conditions under which an
installation persists.

## Concurrent Datahub Sessions

You can run one Datahub session at a time. The limit applies to Datahub itself,
and it counts sessions, not environments or courses. To work in a different
course environment, stop the running session first. See
[Stopping a Session](#stopping-a-session).

### Shell, VS Code, and Batch Jobs

The one-session limit does not extend to work launched from a shell. SSH
sessions, VS Code containers, and batch jobs run alongside a Datahub session,
and alongside each other, in any number. You can launch a container from
`dsmlp-login` while a browser session is open; the two do not conflict.

### Aggregate Resource Limits

Total CPU, memory, and GPU across everything you have running must fit within
the Kubernetes limits set on your namespace and, where GPUs are involved, within
the reservation system's limits. A launch is refused when the total would exceed
them, whatever mix of sessions makes up that total. See
[Running Several Jobs at Once](../running-jobs/job-modes-and-limits.md#running-several-jobs-at-once)
for running several jobs together.

## Stopping a Session

> [!WARNING]
> Signing out does not stop a session, and neither does closing the browser
> tab. The container continues to run and holds its CPU, its memory, and its
> GPU where one is attached.

To stop a session, use **File → Hub Control Panel → Stop My Server**. The
interface may take a short time to reflect the change. A Jupyter session is
also stopped on its own after it has looked idle for at least 3 hours, and a
closed tab can make a running session look idle. See
[Browser Inactivity and Disconnection](../gpu-access/what-ends-a-session.md#browser-inactivity-and-disconnection).

### Stopping an Unreachable Session

If the browser session cannot be reached at all, as with a stale profile or a
page that will not load, use the **manual-resetter** under the services dropdown
at [datahub.ucsd.edu](https://datahub.ucsd.edu). It stops any running servers and
resets the profile, leaving files untouched. See
["Spawn Failed"](sign-in-and-session-problems.md#spawn-failed) for the
procedure.

## Status & Quota Pages

Two pages at datahub.ucsd.edu report storage use and cluster capacity.

| Page | Location | Contents |
|---|---|---|
| Disk usage | [datahub.ucsd.edu/hub/spawn](https://datahub.ucsd.edu/hub/spawn) → **Services** tab → **disk-quota-service** | Your storage in use against your quota |
| Cluster status | [datahub.ucsd.edu/hub/status](https://datahub.ucsd.edu/hub/status) | Cluster nodes, the GPU models on them, and free GPU counts |

> [!WARNING]
> A full quota prevents a session from starting and produces no error message.

See
[Workspace and Personal Quotas](../workspaces-and-storage/your-files-and-quotas.md#workspace-and-personal-quotas)
for the storage pools and their quotas,
[Recovering from a Full Quota](../workspaces-and-storage/your-files-and-quotas.md#recovering-from-a-full-quota)
for freeing space, and
[The Status Page](../gpu-access/quotas-and-availability.md#the-status-page) for
cluster capacity.

## Sign-In Failures

Most failures to reach a session have one of these causes:

- The course does not appear in the course list.
- The disk quota is full, or a package in `.local` breaks the environment.
- The cluster is busy, or the environment's image is slow to download.

See [Sign-In & Session Problems](sign-in-and-session-problems.md) for each one.
