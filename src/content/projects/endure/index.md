---
title: Endure
description: A durable execution engine in development, built with Go and PostgreSQL.
date: "2026-12-31"
featured: true
---

**In development · Go · PostgreSQL**

I’m building Endure to understand what it takes to resume work after a process fails. I’m starting with run ownership. Before a worker can recover a workflow’s progress, the system needs to decide who can take over the run and whose completion it will accept.

## How a run changes hands

Workers register with an HTTP manager, send heartbeats, and request work when idle. The manager stores worker heartbeats and run assignments in PostgreSQL. It assigns the oldest eligible run, which can be a pending run or one held by a worker whose heartbeat has timed out.

1. Worker A claims a run and then loses its connection to the manager.
2. After A’s heartbeat times out, worker B requests work and can claim the same run ID.
3. When A reconnects, it includes the run ID in its heartbeat. The manager tells A that it has lost ownership, so A drops the assignment and can request other work.

The completion endpoint checks ownership against the run record. If the manager records a completion but its response is lost, a retry from the worker that completed the run receives the same acknowledgement. If A tries to complete the run after B takes ownership, the manager rejects A’s request.

## Development status

The worker loop handles registration, heartbeats, and work requests. The completion endpoint and worker client method are implemented, with tests for retries after assignment and completion responses are lost. The worker loop currently stops at tracking assignments.

Workflow execution and replay are future work. A worker can keep running during a network outage, so I still need a way to prevent a worker that has lost ownership from producing external side effects. The completion check protects the run record in PostgreSQL.

## Engineering journal

- [Who Needs to Know a Worker Is Idle?](/blog/who-needs-to-know-a-worker-is-idle/) explains why workers ask for work and the manager chooses which run they get.
- [How I Decide Which Run a Worker Gets](/blog/how-i-decide-which-run-a-worker-gets/) explains how Endure determines which runs are eligible for assignment and orders them in the queue.
- [What a Heartbeat Does in Endure](/blog/what-a-heartbeat-does-in-endure/) explains how the manager tracks worker liveness and how workers check whether they still own their runs.
- [What Should a Worker Own: a Workflow or an Attempt?](/blog/what-should-a-worker-own-a-workflow-or-an-attempt/) covers the trade-off between retrying in place and returning work to the scheduler in an earlier prototype.
- [Making Development Environments Agent-First with tmux](/blog/making-development-environments-agent-first-with-tmux/) walks through a test that disconnects a worker and checks whether the same process resumes heartbeating.
