# Glossary

Look up a term used in the PARASOL (formerly DSMLP) and Datahub documentation.
Entries are in alphabetical order, and each links to the page that covers the
term in full.

## A-C

| Term | Definition | Reference |
|---|---|---|
| Active Directory (AD) | The campus credential set, whose username and password, with Duo, authenticate to both Datahub and the login node. | [Datahub in the Browser](../access/datahub-in-the-browser.md) |
| Anchor mode | The rule that fixes a Service Unit budget window to the calendar, setting the point from which the window is measured. | [Anchor Modes](../gpu-access/service-units-and-budgets.md#anchor-modes) |
| Auditor | A read-only privilege tier held by staff. | [Managing a Group](managing-a-group.md) |
| Background pod (`-b`) | A pod created and left running while the shell returns to the login node. | [Background Pods](../running-jobs/job-modes-and-limits.md#background-pods) |
| Batch job (`-B`) | A job run to completion unattended. | [Batch Jobs](../running-jobs/job-modes-and-limits.md#batch-jobs) |
| Best-effort reservation | A session admitted with no runtime guarantee and no charge. Not enabled on PARASOL. | [Best-Effort Reservations](../gpu-access/reservations.md#best-effort-reservations) |
| Booking | A reservation made ahead in the reservation app, for a window of time. A session launched into the window is admitted ahead of sessions launched without a booking; the session is still launched as usual. | [Reservation Types](../gpu-access/reservations.md#reservation-types) |
| Booking horizon | The rolling limit on how far ahead a booking can end, counted from the moment you make it. | [The Booking Horizon](../gpu-access/reservations.md#the-booking-horizon) |
| Borrowing | The use of idle GPU capacity beyond a workspace's quota. | [Borrowing Beyond Quota](../gpu-access/quotas-and-availability.md#borrowing-beyond-quota) |
| Budget window | The period a Service Unit budget covers before it renews. | [Budget Windows & Cadences](../gpu-access/service-units-and-budgets.md#budget-windows--cadences) |
| Canvas | The campus course site. Canvas carries course membership into Datahub and creates teams from Canvas groups. It does not receive grades from nbgrader or Datahub by any automatic route. | [Scope of the Canvas Integration](../grading/notebook-grading-workflow.md#scope-of-the-canvas-integration) |
| Claim window | The period at the start of a booking by which a matching session must be waiting or running, or the booking is cancelled as a no-show. | [The Claim Window](../gpu-access/reservations.md#the-claim-window) |
| Cluster status page | The page at [`datahub.ucsd.edu/hub/status`](https://datahub.ucsd.edu/hub/status) that lists the GPU models on each node and how many are free. | [The Status Page](../gpu-access/quotas-and-availability.md#the-status-page) |
| Cohort | A group of workspaces whose quotas may sum to more than the physical capacity behind them, so that the reservation app can show no availability while a workspace is still under its quota. | [Cohorts](../gpu-access/quotas-and-availability.md#cohorts) |
| Container | The isolated environment one job runs in, built from an image and run under your own UID without root. | [Root Access and System Packages](../environments/customizing-your-environment.md#root-access-and-system-packages) |
| Course workspace | A workspace covering one course: its lecture timeslots and the discussion sections associated with them. | [What a Workspace Is and What It Controls](../workspaces-and-storage/what-a-workspace-is.md) |
| Cull | Short form of idle culling. | [What Counts as Idle](../gpu-access/what-ends-a-session.md#what-counts-as-idle) |

## D-G

| Term | Definition | Reference |
|---|---|---|
| Datahub | The browser interface to PARASOL at [`datahub.ucsd.edu`](https://datahub.ucsd.edu), comprising JupyterHub, the environment menu, and the services attached to it. | [Datahub in the Browser](../access/datahub-in-the-browser.md) |
| `datahub-base-notebook` | A former base image, no longer built or updated. Derive from `datascience-notebook` instead. | [Legacy Image Names](../environments/standard-images.md#legacy-image-names) |
| `datascience-notebook` | The standard CPU image, containing widely used data analysis libraries from the Python, R, and Julia communities, and the base of the other standard images. | [Image Inheritance](../environments/standard-images.md#image-inheritance) |
| `/datasets` | The cluster-wide directory tree where shared corpora are staged, to be read in place rather than copied. | [Datasets](../workspaces-and-storage/datasets.md) |
| `DeadlineExceeded` | The pod status reported when a container reaches the runtime limit, which does not mean an error in the code. | [The `DeadlineExceeded` Status](../running-jobs/job-modes-and-limits.md#the-deadlineexceeded-status) |
| Declared runtime | How long a session says it will run, which sets the length of its on-demand lease. The default is 1 hour. A command-line launch can declare another. | [Declaring a Runtime](../gpu-access/reservations.md#declaring-a-runtime) |
| disk-quota-service | The service under the **Services** tab at [`datahub.ucsd.edu/hub/spawn`](https://datahub.ucsd.edu/hub/spawn) that reports usage against quota and displays the workspace ID. | [Workspace and Personal Quotas](../workspaces-and-storage/your-files-and-quotas.md#workspace-and-personal-quotas) |
| `dsmlp-login.ucsd.edu` | The hostname of the login node. | [Connecting over SSH](../access/the-login-node.md#connecting-over-ssh) |
| Duo | The campus two-factor prompt, which applies to both web and SSH access. | [Duo Authentication](../access/the-login-node.md#duo-authentication) |
| Eviction | The deletion of a running session because its reservation was cancelled or given to another user, with no warning beforehand. | [Eviction](../gpu-access/what-ends-a-session.md#eviction) |
| Extend | The reservation app's action that adds time to a running job's guarantee: it starts a new booking now, ending later than the job's current reservation, and moves the job onto it. Refusal messages call it "continue". | [Extend](../gpu-access/reservations.md#extend) |
| Formgrader | The nbgrader grading interface, opened from **Nbgrader → Formgrader** in the shared grader account. | [Grader Account](../grading/notebook-grading-workflow.md#grader-account) |
| GHCR | The GitHub Container Registry, where the standard images are published as `ghcr.io/ucsd-ets/<image>:<tag>`. | [Standard Images, Tags, and Pinning](../environments/standard-images.md) |
| `git-pull` link | A URL that fetches a repository into an environment, commonly used to distribute course materials. | [Sign-In & Session Problems](../access/sign-in-and-session-problems.md) |
| Globus | A transfer service for moving large volumes of data in and out of the platform. | [Moving & Sharing Data](../workspaces-and-storage/moving-and-sharing-data.md) |
| GPU class | A GPU size band, rather than a hardware model, requested with `-l gpu-class=<class>`; each workspace is granted access to one or more classes. | [GPU Classes](../gpu-access/gpu-classes.md) |
| Grader account | The single shared account each course receives for nbgrader and formgrader, which, unlike an instructor's own account, holds write permission on the workspace's `public/` directory. | [Grader Account](../grading/notebook-grading-workflow.md#grader-account) |
| Group manager | Another name for workspace manager. | [Managing a Group](managing-a-group.md) |
| Group pool | A Service Unit budget a workspace may hold alongside its members' own budgets. A reservation draws on both. | [The Group Pool](../gpu-access/service-units-and-budgets.md#the-group-pool) |

## H-L

| Term | Definition | Reference |
|---|---|---|
| Home directory | Per-user, per-workspace storage, of which you hold a separate one in every workspace you belong to. | [Workspace and Personal Quotas](../workspaces-and-storage/your-files-and-quotas.md#workspace-and-personal-quotas) |
| Idle culling | The shutdown of a GPU session that holds a GPU and is not using it. | [What Counts as Idle](../gpu-access/what-ends-a-session.md#what-counts-as-idle) |
| Image | The packaged filesystem a container starts from. | [Standard Images, Tags, and Pinning](../environments/standard-images.md) |
| JupyterHub / JupyterLab | The hub that spawns a session, and the notebook interface it spawns; replacing `lab` with `tree` in the URL reaches the older Notebook interface. | [Datahub in the Browser](../access/datahub-in-the-browser.md) |
| Kubernetes | The orchestration system on which the platform runs, in which every job is a pod in a per-user namespace. | [Direct Kubernetes Use and Session Events](../running-jobs/kubernetes.md) |
| `kubesh <pod-id>` | The command that enters one of your own running pods from the login node. | [A Second Shell with `kubesh`](../access/the-login-node.md#a-second-shell-with-kubesh) |
| `launch.sh` | The launcher at `/opt/launch-sh/bin/launch.sh`, which maps command-line parameters into a Kubernetes pod definition. | [`launch.sh` Reference](../running-jobs/launch-sh-reference.md) |
| Launch wrapper | A script such as `launch-scipy-ml.sh` or `launch-datascience.sh` that sets environment variables and then hands off to `launch.sh`. | [Default Resources](../running-jobs/launch-sh-reference.md#default-resources) |
| Length cap | The longest a single reservation can be. The workspace length cap applies to every reservation in the workspace, the member cap to a member's own booking, and the shorter one binds. | [Reservation Length Caps](../gpu-access/reservations.md#reservation-length-caps) |
| Limit and request | The two values Kubernetes holds for CPU and memory: the limit is the value passed at launch, and the request is the amount actually reserved. | [Resource Requests and Limits](../running-jobs/launch-sh-reference.md#resource-requests-and-limits) |
| Login node | The host `dsmlp-login.ucsd.edu`, reached by SSH with AD credentials and Duo, whose home directory `~` is the personal area rather than a course home. | [Connecting over SSH](../access/the-login-node.md#connecting-over-ssh) |

## M-P

| Term | Definition | Reference |
|---|---|---|
| Manual resetter | A service under the **services** dropdown at `datahub.ucsd.edu` that stops your servers, signs you out, and resets your profile while preserving files. | ["Spawn Failed"](../access/sign-in-and-session-problems.md#spawn-failed) |
| Member | The ordinary privilege tier, held by a student in a course or a member of a lab. | [Managing a Group](managing-a-group.md) |
| MIG slice | An isolated share of one GPU card's memory and compute, created with NVIDIA Multi-Instance GPU (MIG). A session on a slice can use only that slice. | [MIG Slices](../gpu-access/gpu-hardware.md#mig-slices) |
| Namespace | The per-user Kubernetes namespace that pods run in, and the unit against which one of the resource tiers applies across everything running at once. | [Resource Tiers](../running-jobs/launch-sh-reference.md#resource-tiers) |
| nbgrader | The in-platform tool for distributing, collecting, and grading assignments, from which grade export to Canvas is manual. | [Grading](../grading/README.md) |
| No-show | A booking cancelled and charged because no matching session was waiting or running when its claim window closed, or soon after the last session under it ended. | [The Claim Window](../gpu-access/reservations.md#the-claim-window) |
| Off-peak | The discounted hours outside the peak evening period. | [Peak & Off-Peak Hours](../gpu-access/service-units-and-budgets.md#peak--off-peak-hours) |
| On-demand lease | The reservation the system creates when a GPU session is launched without a booking, which draws on the Service Unit budget as a booking does. | [On-Demand Lease Charges](../gpu-access/service-units-and-budgets.md#on-demand-lease-charges) |
| Open Learning | The workspace for students in the majors and programs that offer it, for coursework and exploration outside a course workspace or a sponsored project, with access that follows the student's major or program in the Triton Student System (TSS). | [Open Learning](../open-learning.md) |
| `ORG_ON_DEMAND` | The default workspace, for on-demand leases only, that a GPU session naming no workspace is charged to, such as a launch without `-W`. | [The Default Workspace](../gpu-access/reservations.md#the-default-workspace) |
| `OOMKilled` | The pod status reported when a container reaches its memory limit. | [Resource Requests and Limits](../running-jobs/launch-sh-reference.md#resource-requests-and-limits) |
| Otter-Grader, Gradescope | Grading tools used on the platform alongside nbgrader. | [Choosing a Grading Tool & Interface](../grading/choosing-a-grading-tool.md) |
| Overstay | Running a session past the end of its runtime guarantee, unprotected but not charged. | [Overstay](../gpu-access/what-ends-a-session.md#overstay) |
| PARASOL | The Platform for Applied Research, Analytics, Science and Open Learning, the on-premises cluster of CPU and GPU nodes on which Datahub sessions and command-line jobs run, for courses, student projects and research alike, formerly called DSMLP. | [PARASOL and Datahub](../README.md#parasol-and-datahub) |
| Peak weeks | Weeks 6 to 10 of a quarter and finals week, when GPU demand is highest and coursework is served ahead of project and research work. | [Peak GPU Demand](policy.md#peak-gpu-demand) |
| PI (principal investigator) | The researcher who leads a lab and requests its lab workspace. A PI is a workspace manager of the lab. | [Setting Up a Research Lab](../faculty-research-lab.md) |
| Pinning | Fixing a workspace to a dated image tag so that its members are not moved by an image update mid-term. | [Pinning a Workspace](../environments/standard-images.md#pinning-a-workspace) |
| Pod | One running container as Kubernetes represents it; `kubectl get pods` lists the pods in your own namespace. | [Direct Kubernetes Use and Session Events](../running-jobs/kubernetes.md) |
| Pod label (`-l key=value`) | A repeatable attribute attached to a pod at launch, and the means by which `gpu-class` is set. | [Resource and GPU Selection Flags](../running-jobs/launch-sh-reference.md#resource-and-gpu-selection-flags) |
| Preemption | The ending of a session past its runtime guarantee because its GPU is needed, for a booking or to keep a share of the class free. | [Preemption](../gpu-access/what-ends-a-session.md#preemption) |
| `private/` | A per-user, cluster-wide directory that appears unchanged in every workspace and draws on the personal quota rather than any workspace's. | [Where Files Live](../workspaces-and-storage/your-files-and-quotas.md#where-files-live) |
| `public/` | The workspace's shared area, readable by every member, written by the grader account in a course, and drawing on the workspace quota. | [Where Files Live](../workspaces-and-storage/your-files-and-quotas.md#where-files-live) |
| P3 / P4 | University of California data protection levels: P4 data is prohibited on the platform, and P3 data may be permitted after review. | [Data Classification](policy.md#data-classification) |

## Q-S

| Term | Definition | Reference |
|---|---|---|
| Quota, GPU | The ceiling on how many GPUs of each class a workspace may hold at one time, separate from a Service Unit budget. | [What a Quota Is](../gpu-access/quotas-and-availability.md#what-a-quota-is) |
| Quota, storage | Two separate pools: the workspace pool, covering the workspace home, `public/`, and `teams/`, and the personal pool, covering `private/` and following you into every workspace. | [Workspace and Personal Quotas](../workspaces-and-storage/your-files-and-quotas.md#workspace-and-personal-quotas) |
| Researcher mode | A workspace setting under which you can see every reservation in the workspace and book for yourself past the member cap, up to the workspace length cap. | [Researcher Mode](../gpu-access/reservations.md#researcher-mode) |
| Reservation | GPU capacity held for a window of time. A booking is a reservation made ahead, and an on-demand lease is a reservation made at launch. | [Reservations](../gpu-access/reservations.md) |
| Reservation app | The web app at [`reserve.dsmlp.ucsd.edu`](https://reserve.dsmlp.ucsd.edu/) where GPU windows are booked, cancelled, and extended. | [The Reservation App](../gpu-access/reservations.md#the-reservation-app) |
| Reservation event | A Kubernetes event the reservation system writes on a GPU pod, such as `OnDemandLeaseDenied` or `Preempted`. | [Reservation Events](reservation-events.md) |
| Reserve floor | Capacity that ITS keeps unborrowable in each GPU class, so that idle capacity is not always available. | [The Reserve Floor](../gpu-access/quotas-and-availability.md#the-reserve-floor) |
| Resource tiers | The three levels at which resource limits apply to a job: a single pod, the namespace in total, and what is available on request. | [Resource Tiers](../running-jobs/launch-sh-reference.md#resource-tiers) |
| `RITS_RESEARCHER` | The catch-all workspace for researchers without a lab. Research IT assigns researchers to it. | [What One Workspace Covers](../workspaces-and-storage/what-a-workspace-is.md#what-one-workspace-covers) |
| `rstudio-notebook` | The standard image that adds the RStudio environment to `datascience-notebook`; it derives from the CPU image and is not GPU-enabled. | [Standard Images](../environments/standard-images.md#standard-images) |
| Runtime guarantee | The period in which a session cannot be preempted: to the end of its reservation, and through any booking that directly follows it. | [End of a Reservation Window](../gpu-access/what-ends-a-session.md#end-of-a-reservation-window) |
| Runtime limit | The deadline on how long a container may run. | [The Runtime Limit](../running-jobs/job-modes-and-limits.md#the-runtime-limit) |
| `scipy-ml-notebook` | The standard image that adds CUDA/GPU tooling, TensorFlow, and PyTorch to `datascience-notebook`, and the default image for bare `launch.sh`. | [Standard Images](../environments/standard-images.md#standard-images) |
| Senior and junior borrowing | The two borrowing tiers. A junior borrower may borrow only the idle capacity above a deeper reserve floor; the tier applies only when a reservation is made. | [Borrowing Beyond Quota](../gpu-access/quotas-and-availability.md#borrowing-beyond-quota) |
| Service Unit (SU) | A usage credit for GPU time, spent at an hourly rate that each GPU class carries. | [What a Service Unit Is](../gpu-access/service-units-and-budgets.md#what-a-service-unit-is) |
| Slurm compatibility wrappers | The commands `sbatch`, `srun`, `squeue`, and `scancel`, which translate into `launch.sh` and have no Slurm scheduler behind them. | [Slurm Compatibility Wrappers](coming-from-hpc.md#slurm-compatibility-wrappers) |
| Spawn | Starting a browser session from a course's environment menu; a spawn failure is the message returned when the session does not start, and it does not state the cause. | ["Spawn Failed"](../access/sign-in-and-session-problems.md#spawn-failed) |
| Standard image | One of the images ITS maintains, which receive priority support. | [Standard Images](../environments/standard-images.md#standard-images) |

## T-Z

| Term | Definition | Reference |
|---|---|---|
| Team | A group within a workspace, such as a project team, a capstone group, or a subgroup within a lab, holding data scoped to some of its members. | [Sections, Teams and Group Data](../workspaces-and-storage/what-a-workspace-is.md#sections-teams-and-group-data) |
| Team mode | A reservation feature in which a team shares one Service Unit budget, and teammates can see, cancel, and adopt one another's bookings. | [Team Mode](../gpu-access/reservations.md#team-mode) |
| `teams/` | The directory where team-scoped data appears, drawing on the workspace quota. | [Where Files Live](../workspaces-and-storage/your-files-and-quotas.md#where-files-live) |
| TPOC (Technical Point of Contact) | The person a course nominates to lead its customization work, a designation for support purposes rather than a privilege tier. | [Managing a Group](managing-a-group.md) |
| TSS (Triton Student System) | The campus student information system, formerly TritonLink. Course rosters populate from it automatically; auditors and observers are not on it and are added through Canvas. | [Students Enrolled in a Course](../access/when-access-starts-and-ends.md#students-enrolled-in-a-course) |
| Universal Scale Storage (USS) | SDSC storage that can be mounted onto the cluster, supported by Research IT. | [Mounting External Storage](../workspaces-and-storage/your-files-and-quotas.md#mounting-external-storage) |
| Unprivileged container | A container running under your own UID, without root or `sudo`, in a per-user Kubernetes namespace. | [Root Access and System Packages](../environments/customizing-your-environment.md#root-access-and-system-packages) |
| Workspace | The unit for one course, lab, or catch-all population, which anchors its roster, storage, container images, GPU class access, quotas, and budgets. | [What a Workspace Is and What It Controls](../workspaces-and-storage/what-a-workspace-is.md) |
| Workspace manager | The privilege tier held by an instructor, a TA, or a PI. | [Managing a Group](managing-a-group.md) |

## Former Names

<!-- former names: begin -->

**DSMLP**, the Data Science & Machine Learning Platform, is the former name of
PARASOL. It is still part of hostnames and system output, such as
`dsmlp-login.ucsd.edu`.

**Research Cluster** was the name for research work on what is now PARASOL.
Questions about research work go to
[parasol@ucsd.edu](mailto:parasol@ucsd.edu), and Research IT also answers them
at [rcd-support@ucsd.edu](mailto:rcd-support@ucsd.edu).

<!-- former names: end -->
