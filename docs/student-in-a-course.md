# Using Datahub in a Course

This page is for students whose course uses Datahub, working entirely in a
web browser at [datahub.ucsd.edu](https://datahub.ucsd.edu). If you are not
enrolled in such a course, start at [Where to Begin](README.md#where-to-begin).

## Signing In

1. Go to [datahub.ucsd.edu](https://datahub.ucsd.edu) and sign in through
   **UCSD single sign-on** with your campus credentials. Duo applies. Datahub
   has no separate credentials.
2. Select the course. If you are enrolled in more than one course that uses
   Datahub, each course is listed separately. See
   [Belonging to Several Workspaces](workspaces-and-storage/what-a-workspace-is.md#belonging-to-several-workspaces).
3. Select an environment. Your instructor decides what appears in this menu.
   Most courses offer one CPU environment and, where the course uses them, a
   GPU environment.
4. Wait for the environment to start. It often starts in a few seconds. A new or
   rarely used image takes longer, and so does a busy cluster. See
   [Slow Image Download](access/sign-in-and-session-problems.md#slow-image-download).

![The Select Your Notebook Environment page. Two options are listed, each naming a course, its instructor and its term, with the image and its size below, 2 CPU and 8G RAM. A Launch Environment button sits below the list.](images/datahub-spawn-menu.png)

Your files are in the file browser on the left, and they persist between
sessions.

## Starting and Stopping Sessions

> [!WARNING]
> Signing out or closing the tab does not stop your session. The container
> keeps running and holding its resources, including its GPU if it has one. To
> stop it, select **File → Hub Control Panel → Stop My Server**.

A session also ends on its own when it reaches its time limit, or after it has
looked idle for at least 3 hours; closing the tab can make a running session
look idle. A GPU session ends sooner when you leave it idle. Saved files persist
when a session ends; unsaved work is lost. Stopping your session is also how you
release a GPU you have finished with. See
[Stopping a Session](access/datahub-in-the-browser.md#stopping-a-session) and
[Browser Inactivity and Disconnection](gpu-access/what-ends-a-session.md#browser-inactivity-and-disconnection).

### One Datahub Session

You can have one Datahub session running at a time. To start a different
course environment, stop the running one with
**File → Hub Control Panel → Stop My Server**. The limit applies only to
Datahub: work you launch from a terminal runs alongside it. See
[Concurrent Datahub Sessions](access/datahub-in-the-browser.md#concurrent-datahub-sessions).

## Sign-In and Startup Failures

| Symptom | Usual cause |
|---|---|
| Your course is not listed | Your enrollment has not propagated yet. Your instructor can check the roster. See [Students Enrolled in a Course](access/when-access-starts-and-ends.md#students-enrolled-in-a-course) |
| Sign-in fails at the campus sign-on page | A campus credential or Duo problem rather than a Datahub one. The [IT Services (ITS) Service Desk](https://support.ucsd.edu/) handles it |
| "Spawn failed", or the spinner never completes | A failure within moments can come from a full disk quota or a broken package you installed into your own `.local`. A failure after a long wait can come from a busy cluster or a slow download of the environment's image. A stale profile can also prevent a start, and the **manual resetter** under the services dropdown clears it. See ["Spawn Failed"](access/sign-in-and-session-problems.md#spawn-failed) |
| Everything loads but your files are missing | Your session may be in a different course's workspace than you intended. Check which course you selected |

See [Sign-In & Session Problems](access/sign-in-and-session-problems.md) for more
sign-in and startup problems.

## Working in the Course Environment

### Session Resources

Your course session typically begins at 2 CPU cores and 4GB RAM of its own.
Upper limits depend on class size, demand, and capacity. See
[The Browser Session](access/datahub-in-the-browser.md#the-browser-session).

### Directories

Your home directory is private to you and specific to one course. A shared
area that everyone in the course can read is where datasets and starter
notebooks usually appear. A private area follows you into every course you
take. See
[Where Files Live](workspaces-and-storage/your-files-and-quotas.md#where-files-live).

### Storage Quota

Your course home directory holds notebooks and modest data. Use a large
dataset from the shared area rather than making a personal copy. See
[Workspace and Personal Quotas](workspaces-and-storage/your-files-and-quotas.md#workspace-and-personal-quotas)
for the quota sizes.

### Installing Packages

You can install Python packages into your own environment. You cannot install
system-level packages, because containers run unprivileged. If your course needs
a system library, ask the instructor to request it. See
[Installing Python Packages Into a Private Kernel](environments/customizing-your-environment.md#installing-python-packages-into-a-private-kernel)
for the steps and
[Root Access and System Packages](environments/customizing-your-environment.md#root-access-and-system-packages)
for system packages.

### Moving Files

Drag and drop in the file browser handles small files. For larger transfers,
see [Moving & Sharing Data](workspaces-and-storage/moving-and-sharing-data.md).

## Assignments

Most courses distribute, collect, and grade notebooks with tools built into
the environment. Your instructor tells you which tool the course uses and how
to fetch and submit work. If an assignment will not fetch or submit, report it
to your instructor or TA before opening a ticket. See
[Grading](grading/README.md) for the grading tools.

## Using a GPU

If your course offers a GPU environment, select it.

### Service Unit Budget

> [!WARNING]
> Starting a GPU session spends part of your Service Unit (SU) budget, the weekly
> allowance of GPU time that each student in the course has, regardless of
> whether you booked ahead. Launching the session is what authorizes that spend,
> and a session you leave running costs the same as one you are using.

Your course budget renews each week, and you can book GPU time ahead in the
reservation app. If your budget runs out, ask your instructor or TA. They can request an increase, or
book a window on your behalf. A booking they make on your behalf is still
charged to your own budget, and can leave it overdrawn until it renews. See
[On-Demand Lease Charges](gpu-access/service-units-and-budgets.md#on-demand-lease-charges)
and [Service Units & Budgets](gpu-access/service-units-and-budgets.md).

### Idle GPU Sessions

If your GPU session stops using its GPU, idle culling stops it after a period of
idleness. A warning comes first. See
[What Counts as Idle](gpu-access/what-ends-a-session.md#what-counts-as-idle).

### Reservations

If you need a GPU at a known time, reserve one in the reservation app at
[reserve.dsmlp.ucsd.edu](https://reserve.dsmlp.ucsd.edu/). A reservation
guarantees access, not a running job. Booking a window does not start anything.
Launch your notebook as usual during the window, and it goes onto the reserved
capacity ahead of sessions launched without a booking. See
[Reservations](gpu-access/reservations.md).

If you miss the start of a booking, you can still claim it within a short grace
period. After that, the reservation is cancelled, the capacity returns to the
pool, and a cancellation charge applies. The same happens when your session
stops partway through a booking and you do not restart it within about 30
minutes.
Your instructor or TA can waive the charge where warranted. Cancelling at least
24 hours ahead costs nothing; a later cancellation keeps part of the cost. See
[The Claim Window](gpu-access/reservations.md#the-claim-window) and
[The Cancellation Penalty](gpu-access/service-units-and-budgets.md#the-cancellation-penalty).

The reservation system explains why a GPU session is waiting or was stopped in
events on the pod. Datahub shows them while a session starts. See
[Reservation Events](reference/reservation-events.md) for each one.

## Problems in a Running Session

| Symptom | Cause and remedy |
|---|---|
| The kernel keeps dying on a large dataset | Out of memory. Load less at a time, or ask your instructor whether a larger environment is available |
| The notebook is slow and unresponsive | Check what else you have open. Every notebook holds its own kernel and its own memory |
| `[Errno 122] Disk quota exceeded` when saving | Your storage quota is full. See [Common Causes of a Full Quota](workspaces-and-storage/your-files-and-quotas.md#common-causes-of-a-full-quota) |
| Your session ended while you were away | Sessions end when they reach their time limit or after they have looked idle for at least 3 hours, and GPU sessions end sooner when you leave them idle. This is expected. See [Starting and Stopping Sessions](#starting-and-stopping-sessions), [Idle GPU Sessions](#idle-gpu-sessions) and [Browser Inactivity and Disconnection](gpu-access/what-ends-a-session.md#browser-inactivity-and-disconnection) |
| GPU code reports no device found | Your session may not have a GPU. Check which environment you selected |

For problems that need a terminal to diagnose, see
[Working from the Command Line](working-from-the-command-line.md). See
[Error Messages](reference/error-messages.md) for what a message means.

## Duration of Access

You keep access for one additional quarter beyond the term in which the course
ran: a Fall course stays available through the end of Winter. Summer does not
count against a Spring course. Retrieve anything you need before that period
ends. See
[One Additional Quarter](access/when-access-starts-and-ends.md#one-additional-quarter).

## Maintenance and Policy

Datahub may be unavailable during scheduled maintenance for time-sensitive
updates or security patches. Quarterly maintenance ends every running job. See
[Scheduled Maintenance](reference/policy.md#scheduled-maintenance) for the
schedule and [Policy](reference/policy.md) for the rules on acceptable use and
data classification.

## Work That Requires a Terminal

Command-line work uses the same course access as the browser. There is no
eligibility requirement, and you have nothing to request. See
[Working from the Command Line](working-from-the-command-line.md) for SSH,
`launch.sh`, background and batch jobs, VS Code, and GPU classes that a course
menu does not offer.

## Support

Ask your instructor or TA first about course questions, such as assignments,
packages your course needs, and the environment your course provides. Take
platform problems, such as being unable to sign in or the service behaving
differently than documented, to the
[ITS Service Desk](https://support.ucsd.edu/) or
[parasol@ucsd.edu](mailto:parasol@ucsd.edu). In a ticket, name the course, say
what you were doing, give the exact error, and include a screenshot.

See [Response Targets](reference/getting-help.md#response-targets) for ITS
response targets and [Getting Help](reference/getting-help.md) for all support
routes.
