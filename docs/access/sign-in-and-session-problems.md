# Sign-In & Session Problems

Use this page when you cannot sign in to
[datahub.ucsd.edu](https://datahub.ucsd.edu), your course does not appear, or a
session will not start. Most of these failures have a self-service remedy.

| At a glance | |
|---|---|
| Course problems | The instructor or TA first |
| Stale profile or unreachable session | The manual resetter, under the **services** dropdown |
| Platform problems | [parasol@ucsd.edu](mailto:parasol@ucsd.edu) or the [IT Services (ITS) Service Desk](https://support.ucsd.edu/) |

## Campus Sign-In Failures

Datahub sign-in is standard UCSD single sign-on. If you cannot get past the
campus sign-in page, the problem is your campus credential, not Datahub, and the
[Service Desk](https://support.ucsd.edu/) handles it.

## Missing Course

You sign in, but the course you expect does not appear. A missing course usually
means the roster has not reached Datahub yet.

### Roster Loading and TSS Changes

Rosters are loaded into workspaces one business day before the start of the
term, and a change in the Triton Student System (TSS, formerly TritonLink), such
as an add, a drop, or a section change, is reflected in PARASOL (formerly DSMLP) and Datahub by
10am the day following the change. A course that is not listed before those
times has not been loaded yet. Report a course that is still missing after that
time to [parasol@ucsd.edu](mailto:parasol@ucsd.edu). See
[Students Enrolled in a Course](when-access-starts-and-ends.md#students-enrolled-in-a-course)
for how rosters are set up.

### Roster Checks by Course Staff

The instructor or TA is the first contact for a course matter. Course staff can
see the roster and can tell a student who is not yet enrolled from one who is
enrolled but not yet set up. Auditors, observers, and Extended Studies students
are not on the TSS roster that the automatic setup uses, and the instructor adds
them through Canvas. See
[Students Enrolled in a Course](when-access-starts-and-ends.md#students-enrolled-in-a-course).

### Access Outside a Course

No roster grants access for an independent study, a capstone, or a personal
project. You get access for this work by request. See
[Projects & Independent Study](../student-project.md).

## "Spawn Failed"

You are signed in and have selected an environment, but it does not start. How
long the failure takes to appear narrows down the cause:

| When the failure appears | Possible causes |
|---|---|
| Within moments of the start | A full disk quota, or a broken package in `.local/lib` |
| After a long wait | A busy cluster, or a slow download of the environment's image |

A stale profile can also stop a session from starting. The manual resetter
clears it.

### Full Disk Quota

A full disk quota prevents a session from starting and produces no error
message. You can see the quota at
[datahub.ucsd.edu/hub/spawn](https://datahub.ucsd.edu/hub/spawn) → **Services** →
**disk-quota-service**. See
[Workspace and Personal Quotas](../workspaces-and-storage/your-files-and-quotas.md#workspace-and-personal-quotas)
for storage quotas and
[Recovering from a Full Quota](../workspaces-and-storage/your-files-and-quotas.md#recovering-from-a-full-quota)
for freeing space.

### Broken Package in `.local`

Packages under `.local/lib/python3.x/site-packages` load ahead of the packages
the image provides, and one incompatible package can stop a notebook from
starting. Move them aside from a terminal:

*Move the packages aside from a terminal*
```bash
ssh USERNAME@dsmlp-login.ucsd.edu
workspace --list                  # the workspaces you belong to
workspace -c COURSE_ID            # enter the course workspace
mv .local/lib .local/lib.old      # move the offending packages aside
```

Install packages into a virtual environment rather than into `.local`. See
[Customizing an Environment](../environments/customizing-your-environment.md)
for installing packages.

### Busy Cluster

On a busy cluster, a session can wait for CPU, memory, or a GPU until the start
fails. A GPU session started without a booking also waits for the reservation
system to grant it an on-demand lease, which may not happen in time. Start the
session again later. See
[When the Cluster Is Full](../gpu-access/quotas-and-availability.md#when-the-cluster-is-full).

### Slow Image Download

A session cannot start until its environment's image is on the node the session
runs on. How long that takes depends on where the image is:

| Where the image is | How long a start takes |
|---|---|
| Already on the node | Often a few seconds |
| New or rarely used, so it is copied to the node from the cluster's local cache | A few minutes |
| New, so it must be retrieved from off campus, such as Docker Hub or GitHub | Longer delays are possible |

When the image has to be downloaded in full, the start can fail before the
download finishes. A full download of the `scipy-ml-notebook` image can take
about 20 minutes. Start the session again later.

### Stale Profile and the Manual Resetter

The **manual resetter** clears a stale profile. It stops any running servers,
signs you out, and resets the profile. Files are preserved.

1. Open [datahub.ucsd.edu](https://datahub.ucsd.edu).
2. Open the **services** dropdown and choose **manual-resetter**.
3. Click **reset**.

The manual resetter also stops a running session that cannot be reached from
the browser.

### Unexplained Spawn Failures

Report a spawn failure that none of these causes explains, with the time and
the course. See [Reporting a Problem](#reporting-a-problem).

## Links Clicked Before Sign-In

Course materials are often distributed by a link that fetches a repository into
the course environment:

*The form of a course materials link*
```text
https://datahub.ucsd.edu/hub/user-redirect/git-pull?repo=<url-encoded>&urlpath=tree%2F<dir>%2F&branch=main
```

The most common failure of such a link is a click before sign-in. The link needs
a signed-in session to redirect into. Without one, it fails in a way that
resembles a broken link.

To open the link:

1. Sign in at [datahub.ucsd.edu](https://datahub.ucsd.edu).
2. Start the course environment.
3. Click the link.

Clicking a failed link again after signing in also works.

See [Grading](../grading/README.md) for the course grading tools.

## Launches Refused by the Cluster

### GPU Held by an Existing Pod

A launch that reports an exceeded GPU quota means that a pod of yours already
holds the requested GPU. The earlier pod is usually terminating
and clears within a minute or two. If it does not clear, delete it from the
login node:

*Delete the earlier pod from the login node*
```bash
ssh USERNAME@dsmlp-login.ucsd.edu
kubectl get pods
kubectl delete pod <pod-id>
```

### Aggregate Resource Limits

Concurrent sessions are permitted, but their combined CPU, memory, and GPU must
fit within the Kubernetes limits on the namespace and, for GPUs, within the
reservation system's limits. A launch that would take the total past those
limits is refused. To fix it, stop a session or job you are no longer using. No
request is required. See
[Running Several Jobs at Once](../running-jobs/job-modes-and-limits.md#running-several-jobs-at-once)
for running several jobs together.

### 504 Error After a Crash

A notebook that exhausts its memory or runs an infinite loop can take its pod
down. The hub then returns a 504 error until it detects the failure and resets.
To recover:

1. **Delete the pod**
   Delete the pod with `kubectl delete pod`. This shortens the wait for the hub
   to reset. See [GPU Held by an Existing Pod](#gpu-held-by-an-existing-pod).
2. **Run the manual resetter**
   See
   [Stale Profile and the Manual Resetter](#stale-profile-and-the-manual-resetter).
3. **Start the session again**
   Start a new session once the hub no longer returns a 504.

See [Error Messages](../reference/error-messages.md) for other messages and their
causes.

### Sessions Left Running After Sign-Out

> [!WARNING]
> Logging out, closing the tab, and closing a laptop leave the container running
> and holding its resources.

Stop the session with **File → Hub Control Panel → Stop My Server**. See
[Stopping a Session](datahub-in-the-browser.md#stopping-a-session).

## Reservation App Sign-In

The reservation app at
[reserve.dsmlp.ucsd.edu](https://reserve.dsmlp.ucsd.edu/) uses UCSD single
sign-on, like Datahub, but keeps its own session.

### Expired Reservation App Sessions

A reservation app session ends after 8 hours without use, and 24 hours after
sign-in in any case. The app then returns to its login page with the notice
`Your session has expired. Please sign in again.` A booking that was being made
in the wizard is lost. Sign in again and start the booking again.

**Log out everywhere** ends the session on every device at once. Each other
device shows the same notice at its next request to the app, such as opening
another of the app's pages. The device where you selected **Log out everywhere**
returns to the login page with no notice.

### Sign-In Failure Notices

A failed sign-in returns to the login page with one of these notices:

| Notice | Meaning | Fix |
|---|---|---|
| `Your sign-in attempt expired or was started in another browser window. Please try again.` | Sign-in took more than 10 minutes, or you used **Back** or **Refresh** during it | Start again from the login page |
| `Your sign-in provider did not complete the sign-in. Please try again.` | Campus sign-in did not complete | Start again from the login page. If it happens again, write to [parasol@ucsd.edu](mailto:parasol@ucsd.edu) |
| `Your sign-in provider did not return your account details. Please try again, and contact an administrator if this keeps happening.` | Campus sign-in completed but did not pass the account to the app | Start again from the login page. If it happens again, write to [parasol@ucsd.edu](mailto:parasol@ucsd.edu) |
| `Your account's domain is not permitted to use this service.` | You used a non-UCSD account | Sign in with a UCSD account |
| `Your account has been deactivated. Contact an administrator if you believe this is a mistake.` | The reservation app account is deactivated | Write to [parasol@ucsd.edu](mailto:parasol@ucsd.edu) |
| `Sign-in failed. Please try again.` | Sign-in failed for another reason | Start again from the login page. If it happens again, write to [parasol@ucsd.edu](mailto:parasol@ucsd.edu) |

### Form Errors in the Reservation App

When the app rejects a value sent from a form, the message names the field and
the problem, as `field: problem`. The app joins several problems with `; `. For
example, a blank **GPU Count** in the **New Reservation** form on
**Group Reservations** gives `gpu_count: Input should be a valid integer`.
Correct the named field and try again.

## End of Course Access

Course access is retained for a period beyond the term the course ran in. After
that period the course no longer appears. This is expected. Files remain
retrievable for a period afterward, and an extension can be requested. See
[One Additional Quarter](when-access-starts-and-ends.md#one-additional-quarter)
for the period and
[Retrieving Work Before Access Ends](../workspaces-and-storage/moving-and-sharing-data.md#retrieving-work-before-access-ends)
for copying files out.

## Reporting a Problem

Take course problems to the instructor or TA first. For platform problems, email
[parasol@ucsd.edu](mailto:parasol@ucsd.edu) or file a ticket with the
[Service Desk](https://support.ucsd.edu/). Include these details in your report:

- The course
- The system in use (Datahub or `dsmlp-login`)
- The environment name
- The exact command, if there was one
- A screenshot

See [Response Targets](../reference/getting-help.md#response-targets) for the
targets for individual issues.
