---
title: "What Should a Worker Own: a Workflow or an Attempt?"
description: "I weighed keeping workflow history in memory across retries against releasing the run and reloading its history from PostgreSQL."
date: "12/25/2026"
draft: false
featured: true
---

*Update, December 31, 2026. This article describes an earlier Endure prototype. The current implementation focuses on run assignment and handoff. See the [Endure project page](/projects/endure/) for its development status.*

*I'm building Endure, a lightweight durable execution engine written in Go and backed by PostgreSQL. Inspired by Temporal and Cadence, I'm using the project to explore how workflows recover from failures.*

Suppose I use Endure to process an order. The workflow charges the customer’s card and then sends them a receipt.

**On the first attempt**, the charge succeeds. Endure saves the receipt ID in PostgreSQL and keeps a copy in the worker's memory. Sending the receipt fails. Both activities belong to the same workflow attempt, which ends when `ExecuteWorkflowAttempt` returns. The worker then lets go of its copy.

**On the second attempt**, I call `ExecuteWorkflowAttempt` again with the same run ID. Endure loads the workflow's history from PostgreSQL, including the receipt ID the worker just had in memory. It uses that ID to try sending the receipt again without charging the card a second time.

> Why discard the receipt ID from memory at the end of the first attempt only to read it back from PostgreSQL at the start of the second?

## Keeping the workflow in memory

Each time a worker claims a workflow run, Endure loads the history of its completed activities into a `WorkflowContext`. The context tracks which step comes next and what each completed step returned.

```go
nextStep int                  // Index of the next activity to replay or execute.
history  map[int]recordedStep // Completed activities keyed by step index.
```

On the first attempt, the workflow calls `wc.RunActivity` to charge the card.

1. The context looks for a recorded activity at step zero. The history is empty.
2. Endure runs the callback to charge the card.
3. Endure saves the activity name, arguments, and result in PostgreSQL.
4. Endure adds the same record to the in-memory history.

By the time sending the receipt fails, the worker has everything it needs to replay the charge.

If I let the worker keep the workflow through its retries, the next attempt could use the history already in memory.

1. The worker resets `nextStep` to zero and calls the workflow function again.
2. When the workflow reaches `charge_card`, Endure compares the activity name and arguments with the recorded step.
3. If they match, Endure returns the saved receipt ID without invoking the callback.
4. The workflow tries to send the receipt again.

I'd save completed activities in PostgreSQL either way. The difference is how the worker prepares for the next attempt.

- If the worker keeps the context, it can prepare for replay with a single assignment, `nextStep = 0`.
- If the worker releases the claim, the next worker has to claim the run and query PostgreSQL for the history. It then scans the returned rows to rebuild the map.

For an immediate retry, I'd much rather reset the cursor. But there's another decision tucked away in that retry loop.

## Should the retry go next?

Endure doesn't have an automated scheduler or a cooldown policy yet. In the order scenario above, I trigger the retry myself. What should happen once Endure makes that decision?

Suppose another workflow is already waiting when sending the receipt fails. Maybe the request just timed out, so I might set the cooldown for the first retry to zero.

If the worker loops back and tries again, I've given the order priority over everything else waiting for that worker. If the worker releases the claim, the scheduler can consider the order alongside the rest of the queue. The order is eligible immediately either way. Does it need to go first?

```mermaid
flowchart TD
    A["Receipt delivery fails"] --> B{"Who picks the next task?"}
    B -->|Retry in place| C["Worker retries the order"]
    B -->|Release and reschedule| D["Scheduler considers both workflows"]
    D --> E["Retry the order first"]
    D --> F["Run the waiting workflow first"]
```

Now suppose the second attempt fails too. I might want to wait 30 seconds before trying a third time. This is where the analogy to multiprogramming in operating systems made sense to me. Just as another process can use the CPU while one waits for I/O, another workflow could use the worker while the order waits.

What I liked about releasing the claim was that I could make that scheduling decision after *every* attempt, even when there was no wait.

## Claiming one attempt at a time

For Endure, I decided to have a worker claim one attempt at a time. After a retryable failure, the worker releases the run so the orchestrator I plan to build can choose what runs next.

### Claiming the run and counting attempts

When the caller dispatches a run, `ExecuteWorkflowAttempt` claims it with a single PostgreSQL update.

```sql
UPDATE workflows
SET status = $2, attempts = attempts + 1, updated_at = NOW()
WHERE run_id = $1 AND status = $3 AND attempts < $4
RETURNING attempts
```

The same update moves the run from `pending` to `running` and increments the attempt count. If two workers race to claim a pending run, only one can win that claim.

### Recording the outcome

After a successful claim, the worker follows these steps.

1. It loads the workflow's history.
2. If the history loads successfully, it calls the workflow function once.
3. It records the outcome.

| Outcome | Run status |
| --- | --- |
| The workflow succeeds | `completed` |
| An activity name or its arguments differ during replay | `paused` for investigation |
| A retryable error occurs with attempts remaining | `pending` |
| A retryable error occurs on the third and final attempt | `failed` |

Why pause? Suppose the workflow now asks to charge a different amount at step zero. Returning the old receipt ID would imply that the new amount had been charged. Retrying the same code would hit the same mismatch, so Endure pauses the run for investigation.

Here's what happens after the first receipt failure.

1. The worker returns the run to `pending` and exits `ExecuteWorkflowAttempt`.
2. The caller can now give that worker another workflow.
3. When it's time to retry the order, any available worker can take it, including the one that processed it originally.

## The cost of starting another attempt

Suppose the receipt service is down for those 30 seconds. A worker waiting inside a retry loop would spend the entire outage holding on to the order. If there's a backlog of workflows that don't use the receipt service, releasing the claim gives that worker 30 seconds to make progress on them.

What does that opportunity cost? In the order scenario, the next worker reads a single recorded activity. If sending the receipt came after hundreds of completed activities, Endure would still load them in one query, but the worker would have to rebuild hundreds of entries in the history map.[^history]

Both approaches replay the workflow from the beginning and decode saved results as they go. Keeping the context saves the work of fetching and rebuilding the history. I'd favor that approach for a long workflow that's likely to retry immediately on an empty queue.

With other work waiting, though, I'd be willing to read the order's history again so that a delay in sending receipts doesn't also delay unrelated workflows.[^cache]

## Who decides when to retry?

I picture the orchestrator starting with a list of new runs and retries whose cooldowns have expired. When a worker becomes available, the orchestrator chooses one run from that list and dispatches its ID.

A zero cooldown puts the order on the list as soon as sending the receipt fails. Whether the order goes to the front of the list is a separate decision.

That's why I chose one attempt per claim for Endure. I still want the option to try sending the receipt three times in a row. I just want to be able to reconsider what should run next after each failure.

[^history]: Writing this made me wonder whether it would be faster to have PostgreSQL return the history as a single JSON object keyed by step index. The worker would still have to decode it into a map. I'd want to compare the time spent building and decoding that object with the time it takes to scan individual rows as histories grow.

[^cache]: I've also considered caching replay history in Redis to reduce reads from PostgreSQL. I'd want to measure how often retries could reuse a cached history and how much time that would save compared with reading from PostgreSQL.
