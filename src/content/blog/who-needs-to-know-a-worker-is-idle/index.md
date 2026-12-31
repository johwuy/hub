---
title: "Who Needs to Know a Worker Is Idle?"
description: "Why I let Endure's workers decide when to ask for work and the manager decide which run they get."
date: "12/31/2026"
draft: false
---

*I’m building [Endure](/projects/endure/), a durable execution engine in Go and PostgreSQL.*

I was already storing worker IDs, heartbeat timestamps, and run assignments in PostgreSQL, so adding an `idle` flag seemed natural. But does the manager actually need to track whether each worker is idle?

## Who makes the first move?

Suppose a run is pending, waiting to be assigned, and worker A is free. I considered two approaches:

- **Push (manager-initiated):** The manager finds an available worker and assigns the run to it. The worker then needs to learn about its assignment, either through a notification from the manager or by polling for assigned work. The worker does not need to decide when to request work, but the manager needs to determine which workers are available, either by combining heartbeat and assignment data or by receiving explicit capacity updates.
- **Pull (worker-initiated):** The worker maintains its own state and asks the manager for work when it believes it has capacity. The manager does not have to independently determine when a worker is idle; it makes the assignment decision in response to the request.

I don't think either approach is inherently better. For Endure, I chose the pull approach because it requires less back-and-forth in this design. Worker A sends `POST /workers/request-work` with its worker ID, signaling that it is ready for work, and the manager can return a run ID in the same exchange.

I might choose differently if the manager launched a short-lived worker for a specific run. In that case, the manager already knows which run the worker was started for. Endure uses long-lived workers that can decide when they are ready to ask for work again.

The worker decides when it has capacity. The manager decides which run it can take and records who owns it.
