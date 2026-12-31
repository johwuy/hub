---
title: "Making Development Environments Agent-First with tmux"
description: "How I used tmux and reusable test scripts to give a coding agent control over a running distributed system and a way to verify its own work."
date: "12/28/2026"
draft: false
featured: true
---

During my internship at IBM, a coding agent could help me make a backend change, but I still had to start the proxy for our testing environment, push my changes, and invoke the gRPC endpoint myself to see whether it worked.

The agent was helping me write code; I was still the one operating the system to test it.

While building my own project, I started thinking about that split again.

> What would it take for an agent to verify its own changes against a running application?

## Giving an agent a persistent terminal

[tmux](https://github.com/tmux/tmux/wiki/Getting-Started) is a terminal multiplexer. It lets a coding agent run a server in one window and a client in another, keeping both processes running between interactions.

Through tmux's CLI, an agent can interact with a session without attaching to it, sending keystrokes to a particular pane and retrieving its terminal output.

### Starting and inspecting a process

For example, from a project directory with an npm development server, an agent could run:

```sh
tmux new-session -d -s dev -n server
tmux send-keys -t dev:server.0 'npm run dev' C-m
tmux capture-pane -pt dev:server.0 -S -100
```

The last command retrieves the visible terminal output and up to 100 additional lines of scrollback. The agent can inspect startup logs, check for errors, and return to the same terminal later while the server stays running.

tmux isn't the only way for an agent to manage background processes, nor does it grant network access on its own.[^network] What it gives the agent is a way to interact with processes that outlive an individual tool call.

## Guiding the agent through a test

### An early milestone in Endure

I'm building Endure, a durable execution engine in Go. One of my early milestones is establishing communication between a manager and workers running as separate processes.

Workers send periodic heartbeats to the manager, which records them in PostgreSQL. This lays the groundwork for detecting unavailable workers and reassigning their work.

I installed [popbones/tmux.skill](https://github.com/popbones/tmux.skill) in Codex, the coding agent I use, with instructions for creating named sessions, running commands in specific panes, inspecting output, and cleaning up processes. In Endure's agent instructions, I tell Codex to use that skill when testing the manager and workers.

### Exploring worker failures

I wanted to understand how a worker behaves when it stops communicating with the manager. I knew which behaviors I wanted to test, but I hadn't yet decided how to structure the test scripts.

I started by guiding Codex through two scenarios using tmux:

1. **Worker termination:** Start a manager and a worker, kill the worker after five seconds, and query its last heartbeat in PostgreSQL.
2. **Network outage:** Start a manager and a worker, disconnect the worker for a configurable duration without killing it, and check what happens when it reconnects.

Codex figured out how to run the processes, query the database, and interrupt the connection using a local TCP proxy. I guided it by describing what I wanted to observe, rather than specifying the shell commands it needed to run.

The experiments showed two behaviors:

- **Worker stopped:** Its last heartbeat timestamp in PostgreSQL stopped advancing.
- **Connection interrupted:** After we restored the connection through the proxy, the running worker resumed sending heartbeats under the same worker ID without registering again.

## From scenarios to reusable actions

I asked Codex to preserve the experiments as scripts so we could rerun them. My first approach was to write a script for each complete scenario, from starting the manager and worker to simulating the failure.

As we developed the second scenario, I realized that several operations were useful on their own. Instead of starting a new manager and worker for each test, I could start a test session once and decide which workers to spawn, kill, disconnect, or reconnect.

I asked Codex to extract those individual actions and make them accessible through a single entry point. The scenarios could then compose the same actions. I hadn't designed this interface upfront; its structure emerged from the tests I wanted to run.

*Harness update. The commands below show the harness used for this experiment. In the current [Endure](/projects/endure/) harness, read `manager.log` and `worker-*.log` under `/tmp/endure-outage-$(id -u)/`. Use `disconnect-worker` and `reconnect-worker` with the same worker ID to replay the outage.*

### Starting a test session

Starting a manager and two workers is one command:

```sh
bash scripts/test.sh start 2
```

I can watch the manager's heartbeat logs in another terminal to find the ID of the worker I want to test.

```sh
bash scripts/test.sh logs
```

### Individual actions

I can save a UUID from those logs as `WORKER_ID` and choose from the following actions:

```sh
bash scripts/test.sh spawn-worker
bash scripts/test.sh disconnect-worker "$WORKER_ID"
bash scripts/test.sh reconnect-worker "$WORKER_ID"
bash scripts/test.sh kill-worker "$WORKER_ID"
```

### Composing a scenario

I can also run a scenario using those same controls:

```sh
bash scripts/test.sh test-worker-outage "$WORKER_ID" 15
```

The outage scenario disconnects the selected worker for 15 seconds, reconnects it, and verifies that its heartbeat resumes under the same worker ID. It uses the same operations exposed as individual actions.

When I'm finished, `bash scripts/test.sh stop` tears down the test session and removes its test worker rows.

The scenario passed against my local database. When I implement stale ownership handling, I can build on the same actions to test what happens when a worker returns after its work has been reassigned.

## Teaching the agent once

The first time we ran the experiment, the agent had to figure out how to launch the processes, intercept the network connection, select a worker, and query the database.

The next time I want to test a 30-second outage, I can ask the agent to run the existing scenario with a different argument.

What started as a conversation about how to test the system is now a reusable capability:

- A new agent that wasn't part of our original conversation can run the scenario. So can I, weeks later, without having to remember the entire procedure.
- The agent can execute the script instead of spending model turns and tokens regenerating the commands we already worked out.
- I can rerun the same experiment after changing the application and compare its behavior against the same expectations, rather than asking the agent to devise a new test each time.

## Looking back at my internship

I used a browser-based UI to interact with gRPC endpoints during my internship. [grpcurl](https://github.com/fullstorydev/grpcurl) lets us make gRPC requests from the command line instead, using the service's protobuf definitions or server reflection.

I could imagine combining it with tmux: keep the testing proxy running in one window, invoke the API from a script, and check the response against the behavior I expect. This would give an agent a way to interact with the backend without waiting for me to make each request manually.

## Making verification easier

Lauren Tan ([@poteto](https://x.com/poteto)) discusses a similar idea in pstack's approach to [verification skills](https://github.com/cursor/plugins/blob/main/pstack/skills/create-verification-skill/SKILL.md): give an agent the means to exercise an application and collect evidence about whether its changes work.

In [Making Repositories Agent-First](/blog/making-repositories-agent-first-rethinking-context-retrieval/), I explored how we could make the right context cheaper for an agent to discover. Making the development environment agent-first is about making the right evidence easier to collect.

For Endure, tmux, project-specific test scripts, and instructions for when to use them give the agent a reusable way to exercise the running system and determine whether its changes work.

[^network]: In my test, local TCP connections to the manager and database required permission beyond Codex's default sandbox. The tmux skill manages the processes; the agent's sandbox and approval settings still determine which connections it is allowed to open.
