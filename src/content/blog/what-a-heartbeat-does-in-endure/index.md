---
title: "What a Heartbeat Does in Endure"
description: "A heartbeat tells the manager when it last heard from a worker and tells the worker whether it still owns its run."
date: "12/31/2026"
draft: false
---

*I’m building [Endure](/projects/endure/), a durable execution engine in Go and PostgreSQL.*

## How does the manager know if a worker is alive?

My first idea came from load balancer health checks. Each worker would expose a health endpoint, and the manager would call it periodically. If the worker replied, the manager would know it could reach that worker.

I later learned about worker-initiated heartbeats. Each worker sends a message to the manager every few seconds, and the manager records when it last heard from that worker.

I chose based on where I wanted the responsibility to sit. If the manager schedules every health check, a failure in its polling loop can stop checks for every worker. In Endure, each worker schedules its own heartbeat. The manager is still responsible for receiving heartbeats and recording when they arrive, so an outage there still interrupts liveness tracking.

## What the manager learns

When a heartbeat arrives, the manager updates the worker’s `last_heartbeat` timestamp in PostgreSQL. An idle worker sends just its worker ID and gets an acknowledgement.

If the manager hasn’t heard from a worker within the timeout, the worker might have crashed or lost its connection. Its run becomes eligible for reassignment. The run stays with its current owner until another worker claims it. [How I decide which run a worker gets](/blog/how-i-decide-which-run-a-worker-gets/)

## What the worker learns

A worker can stay running through a network outage with a run ID still in memory. If another worker claims that run during the outage, the returning worker needs to learn that the assignment changed.

I extended the heartbeat to carry the worker’s run ID when it has one. In the reply, `owns_run: true` means the run is still assigned to that worker. When the reply says `owns_run: false`, the worker clears the run from memory and asks for work. If the heartbeat gets no reply, the worker keeps the run ID and checks again on its next heartbeat.

I checked this by disconnecting a worker, watching the same run ID move to a second worker in PostgreSQL, then reconnecting the first worker. Its log showed `lost assignment` for that run. The manager also checks ownership when it receives a completion request, since the heartbeat reports who owns the run at the time of the check.
