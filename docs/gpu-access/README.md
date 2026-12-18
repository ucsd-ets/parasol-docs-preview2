# GPU Access

A reservation system manages GPU access on PARASOL (formerly DSMLP). If your course, project, or research needs a GPU, start here to choose a
GPU class, reserve time, and plan the Service Units your sessions spend.

| Page | Covers |
|---|---|
| [GPU Classes](gpu-classes.md) | GPU class sizes, choosing and requesting a class, preset classes on Datahub, a missing or misspelled class label, and confirming the allocation. |
| [Workloads by GPU Class](workloads-by-gpu-class.md) | Estimating GPU memory, differences within a class, and example course and research work for each class, with the cards and slices behind it. |
| [GPU Hardware & CUDA](gpu-hardware.md) | Specifications of the cards and MIG slices that can back a GPU class, how MIG slices divide a card, supported CUDA versions, and CUDA profiling. |
| [Reservations](reservations.md) | Reservation types, booking ahead and launching without a booking, the claim window, length caps, best-effort reservations, team mode, and routes to more time. |
| [Service Units & Budgets](service-units-and-budgets.md) | What spends Service Units, hourly rates, budget sizes and windows, the cancellation penalty, and the routes available when a budget runs out. |
| [Quotas, Cohorts & Availability](quotas-and-availability.md) | GPU quotas, borrowing beyond quota, cohorts, the symptoms of a full cluster, the status page, and requesting a quota increase. |
| [What Ends a Session](what-ends-a-session.md) | Idle culling, the end of a reservation window, overstay, preemption, and maintenance closures. |

## How GPU Access Works

A GPU request names a GPU class, a size band of GPU memory, and each workspace
is granted access to some of the classes. A session spends Service Units from
your budget at an hourly rate that its class carries, whether you booked ahead
or launched on demand. A booking holds capacity for a window you choose in the
reservation app, and a launch without a booking gets an on-demand lease. Each
reservation guarantees a session its runtime, and a session past its guarantee
can be stopped when its GPU is needed. Idle culling stops a GPU session that
holds a GPU and is not using it. See [GPU Classes](gpu-classes.md),
[Service Units & Budgets](service-units-and-budgets.md),
[Reservations](reservations.md) and [What Ends a Session](what-ends-a-session.md)
for each.
