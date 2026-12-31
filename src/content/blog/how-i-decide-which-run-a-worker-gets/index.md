---
title: "How I Decide Which Run a Worker Gets"
description: "How Endure determines which runs are eligible for assignment and chooses between them when a worker asks for work."
date: "12/31/2026"
draft: false
---

*I’m building [Endure](/projects/endure/), a durable execution engine in Go and PostgreSQL.*

A run is a single execution of a workflow, identified by a run ID. When a worker asks for work, the manager has to decide which runs are eligible and which one to assign.

## Which runs are eligible for assignment?

Once a worker’s heartbeat expires, should the manager keep its run reserved in case the worker returns, or let another worker take it?

1. Worker A claims a run and then loses its connection to the manager.
2. A’s last heartbeat is more than 30 seconds old. The manager cannot tell whether A has failed or is temporarily disconnected.
3. Worker B asks for work.

I chose to make the run eligible for reassignment once A’s heartbeat times out.

I considered two approaches to handling timed-out workers.

- **Proactive:** Periodically find runs whose owners have stopped sending heartbeats, clear their ownership, and set them back to `pending`. Workers asking for work would only need to look for pending runs.
- **Reactive:** When a worker asks for work, include runs whose owners have timed out alongside pending runs in the pool of eligible runs.

I chose the reactive approach because it has fewer moving parts. Polling would likely require a background goroutine, a configurable polling interval, and periodic database queries even when no worker is available to take over a run. Since idle workers already ask the manager for work, I only need to look for these runs when there is a worker ready to claim one.

When B requests work and the manager selects A’s run, it changes the owner directly from A to B in a transaction. The run keeps its ID and stays `assigned` throughout the handoff.

If A reconnects and refreshes its heartbeat before the handoff, its run becomes ineligible for reassignment again. If A reconnects after B takes it, its next heartbeat carrying the old run ID receives `owns_run: false`.

While I haven’t benchmarked either approach, the reactive design has fewer moving parts and eliminates an intermediate ownership transition.

## How do we choose between eligible runs?

1. Run A arrives and remains pending.
2. Run B arrives later and remains pending.
3. A worker asks for work.

Both runs are eligible for assignment. Which one should the worker receive?

I chose first-in, first-out (FIFO) as the default scheduling policy. Eligible runs are ordered by `created_at`, using `run_id` to break ties. In this scenario, the worker receives Run A if it can claim it.

I could introduce other scheduling criteria, such as explicit run priorities or progressively deprioritizing runs after repeated failed attempts. But my goal with Endure is to explore durable execution rather than sophisticated scheduling policies, so FIFO is sufficient for now.

The same ordering applies to runs that become eligible again after a heartbeat timeout. A run gets a new `assigned_at` when it changes hands but keeps its original `created_at`, preserving its place in the queue.

Putting eligibility and ordering together, the candidate selection inside the assignment statement looks like this, using the default 30-second timeout:

```sql
SELECT run_id FROM runs
WHERE status = 'pending'
   OR (status = 'assigned' AND EXISTS (
        SELECT 1 FROM workers AS owner
        WHERE owner.worker_id = runs.worker_id
          AND owner.last_heartbeat < statement_timestamp() - INTERVAL '30 seconds'
        FOR SHARE OF owner SKIP LOCKED
   ))
ORDER BY created_at, run_id
LIMIT 1
FOR UPDATE SKIP LOCKED;
```

### When two workers request work concurrently

The query uses `FOR UPDATE SKIP LOCKED` on the candidate run. If two idle workers ask at once and one has locked the oldest eligible run, the other can look for the next candidate.

## When SQL queries interleave

A less obvious race condition occurs between a worker refreshing its heartbeat and the manager reassigning its run.

I initially assumed that because the timeout check and ownership update happen in a single SQL statement, the assignment would execute from start to finish before another query could intervene. But PostgreSQL can execute queries from different transactions concurrently. A query that starts first does not necessarily finish first.

Consider the following interleaving without a lock on the previous owner's worker row:

| Reassignment transaction | Heartbeat transaction |
| --- | --- |
| Reads A’s expired heartbeat | |
| Updates the run’s owner to B (uncommitted) | |
| | Refreshes A’s heartbeat |
| | Reads the run’s last committed owner: A |
| | Commits and reports that A still owns the run |
| Commits the ownership transfer to B | |

Under PostgreSQL’s default [`READ COMMITTED`](https://www.postgresql.org/docs/current/transaction-iso.html#XACT-READ-COMMITTED) isolation level, A’s heartbeat cannot see B’s uncommitted ownership change. The two transactions access the same tables in opposite directions: reassignment reads from `workers` and writes to `runs`, while the heartbeat writes to `workers` and reads from `runs`.

To coordinate them, the reassignment query uses `FOR SHARE SKIP LOCKED` on the previous owner’s worker row. The manager does not modify this row; it only needs to prevent heartbeat updates until the ownership transfer commits, so a shared lock is sufficient.

If the heartbeat update acquires its lock first and is still in progress, the manager skips that candidate. If the manager acquires its shared lock first, the heartbeat update waits until the handoff transaction finishes. The heartbeat then checks ownership in a separate SQL statement, where the committed transfer is visible.