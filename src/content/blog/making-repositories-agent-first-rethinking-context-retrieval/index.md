---
title: "Making Repositories Agent-First: Rethinking Context Retrieval"
description: "How language servers, code graphs, and other retrieval mechanisms could make repositories cheaper for AI agents to navigate without relying on more upfront context."
date: "12/20/2026"
draft: false
---

During my internship at IBM, I noticed how much time coding agents spent finding the right code before they could solve a problem. An agent might spend several turns running `grep` or `find` and reading entire files just to orient itself in the repository. Each search and file read takes time, consumes tokens, and can fill the context window with information that is not relevant to the actual task.

Google's recent release of **Spanner Code Graph (SpannerCG)**[^spannercg] made me think about a question that goes beyond the tool itself:

> If AI agents are going to be regular contributors to a repository, why not design the repository to be easier for them to navigate in the first place?

This also connects to a point Lauren Tan ([@poteto](https://x.com/poteto?lang=en)) has made: as agents begin writing more of the code, the environment those agents work in becomes an important design surface. Making verification easier (through better tests, for example) is one instance of that idea. Making navigation and context retrieval cheaper is another.

## The cost of finding context

I think of an LLM as a black box that receives an input and produces an output. The agent harness manages the conversation, exposes tools to the model, executes the tools the model chooses to call, and returns their results. The model and the harness together determine what enters the context over the course of a task.

![Conceptual diagram of an AI agent harness and the environment around the model.](https://xmpro.com/wp-content/uploads/2026/05/image-1-what-is-an-agent-harness.jpg)

*Source: [XMPro, Your AI Agent Needs a Harness](https://xmpro.com/your-ai-agent-needs-a-harness-heres-what-that-means-for-industrial-operations/).*

Code that exists in a repository is not automatically available to the model. The harness has to bring the relevant contents into context. A larger context window gives the model more room, but it does not make irrelevant tool results more useful.

One approach to context retrieval is to cast a wide net and rely on the model to determine which information is relevant. This gives the model an opportunity to discover unexpected relationships, but also requires it to process potentially irrelevant information.

More selective retrieval moves some of that filtering upstream, at the risk of excluding information that might have been useful. How much of that work can we delegate to retrieval tools without compromising the model's ability to investigate?

## How agents retrieve context today

Dynamic context retrieval is not a new concept. Every time an agent runs `grep` to locate a function instead of receiving the entire repository upfront, it is retrieving context based on the task.

The question is how efficiently the agent can retrieve that context. Repeated searches may return useful clues, but the model still has to interpret those results and decide what to look at next. Different retrieval mechanisms can reduce how much of this work the agent has to orchestrate itself.

| Mechanism | Retrieval approach | Example question |
| --- | --- | --- |
| Text search | Match text or patterns | Where does this error message appear? |
| Language Server Protocol (LSP) | Navigate language-aware symbols and references | Where is the function being called here defined? |
| Code graph | Query relationships and traverse dependencies | Which callers depend on this function, directly or indirectly? |
| Vector search | Retrieve semantically similar passages or code | Where might the application implement contract renewal? |

These approaches are complementary. Text search works well when the agent already has a good guess at the wording, for example, searching with patterns like `grep -RE 'renewContract|updateContract|contractRenewal' src/`. Similarity search is more useful when the agent knows the concept it is looking for but not the exact vocabulary used in the codebase.

## Giving an agent the tools I already have in my IDE

Something I find particularly interesting is the Language Server Protocol (LSP).[^lsp]

As a developer, if I want to know where a function is defined, I usually do not search the entire repository for every occurrence of the function's name. I can use Go to Definition in my IDE. If I want to understand where the function is used, I can find its references.

The language server supplies the language-specific understanding behind those operations, often using a compiler or type checker to resolve symbols. LSP standardizes how development tools communicate with that server. This is what makes a symbol lookup different from searching for a string with the same name.

A coding agent does not automatically have those capabilities simply because it can open and read the same files. Its harness has to expose that language intelligence as tools. Oh My Pi has language server integration,[^omp] Pi supports it through extensions,[^pi] and Claude Code can access language servers through code intelligence plugins.[^claude-code]

### From text search to symbol navigation

Suppose I ask an agent to investigate an issue with updating a contract. A simplified call path might look like this:

```mermaid
flowchart LR
    A[Update contract endpoint] --> B[Contract service]
    B --> C[Database operation]
```

An agent relying on text search might read the endpoint, search for the service method by name, read several matches, and repeat the process to find the database operation. If multiple types have a method with the same name, it has to figure out which one is actually being called.

With LSP, the agent can search for symbols across the workspace even if it does not know which file to open. If it already has a call site, it can ask for the definition at that position and follow the resolved symbol. It can find references to that symbol, inspect its type information, and, where the language server supports it, explore its call hierarchy. It can then read the relevant source ranges rather than opening every matching file in full.

The model still has to understand the code. What has changed is how much reasoning it needs to spend on finding it. A well-chosen symbol lookup can avoid several rounds of text searches and file reads, potentially reducing latency and the amount of irrelevant information brought into context.

## Why SpannerCG caught my attention

SpannerCG builds a queryable graph from a repository's code. Symbols such as functions and classes are represented alongside relationships such as function calls, imports, and references. Through the Model Context Protocol (MCP), an agent can retrieve relevant source snippets and explore those relationships.

### How SpannerCG differs from LSP

Much of what SpannerCG offers overlaps with what a language server can already do. If the agent only needs the definition of a function or its direct references, LSP is often enough. It also has the advantage of reflecting the current working tree, including uncommitted changes, when the language server is synchronized with it.

#### The navigation loop

The more interesting difference is how the two approaches scale to larger structural questions. Suppose I want to know what might be affected if I change the database operation in the previous example.

Even with LSP, exploring a larger set of relationships can still be expensive. A reference lookup can return multiple results, but it does not automatically explore the references of those results. The agent often has to navigate one layer at a time: retrieve references, decide which symbols to follow, then query those symbols. This resembles an **N+1 query problem** when a single lookup leads to additional queries for multiple related symbols.

Those additional tool calls can require more model turns and introduce more context tokens. The agent may also spend additional turns investigating references that ultimately prove irrelevant to the task, increasing token consumption without advancing its understanding of the problem.

```mermaid
flowchart TD
    A[Find symbol definition] --> B[Get references]
    B --> C{Enough context?}
    C -->|No| D[Select next relevant symbol]
    D --> A
    C -->|Yes| E[Continue the task]
```

A harness could also implement recursive traversal over LSP, consolidating multiple language server requests into a single tool call. This reduces the need for model involvement in traversal, even if the underlying navigation operations remain the same. The trade-off between selectivity and recall still applies: following more branches may uncover useful relationships, but it can also return more irrelevant context. Filtering the results more aggressively may miss useful information.

#### Retrieving relationships in fewer steps

A code graph is interesting in part because it can reduce that pattern. Instead of asking the agent to reconstruct a relationship chain through a sequence of local navigation operations, a graph query can return a relevant portion of the structure and its associated source more directly. The same graph can also be shared across agents, and a shared Spanner instance can serve graphs for multiple repositories.

A queryable graph also lets us express constraints on the relationships we want to retrieve. If we already know the entry point and the database operation we are interested in, a query against the underlying graph could retrieve the indexed call paths connecting those symbols.[^spannercg-codelab][^spanner-paths] This can reduce both the number of navigation steps the model has to orchestrate and the amount of unrelated context returned to it.

This does not make the graph strictly better than LSP. Language servers can maintain indexes and support complex queries, and for precise navigation within the current working tree, a language server is often enough. What SpannerCG highlights is the possibility of making **relationship-heavy exploration cheaper to compose** and treating the structural map as **shared, persistent infrastructure** rather than something each agent has to rediscover. Whether that is cheaper in practice depends on the task, existing retrieval tools, and the cost of keeping the graph up to date.

## Making the repository agent-first

When I started thinking about SpannerCG, I saw it as a way to make repositories more agent-first. Now I see it as one example of a broader opportunity in how agents acquire context.

LSP, code graphs, text search, and vector search give agents different ways to discover information. They are useful at different scales and for different kinds of problems.

Teams already treat tests and CI as part of supporting reliable changes. Retrieval infrastructure, including language servers, indexes, and code graphs, is starting to look like part of the same category of investment.

> Making a repository agent-first is not necessarily about providing agents with more context upfront. It is about making the right context cheaper to discover when needed.

[^spannercg]: Google Cloud. [SpannerCG: Open-source code graph indexer and agent integration](https://github.com/cloudspannerecosystem/spannercg). GitHub repository.

[^lsp]: Microsoft. [Language Server Protocol: Official documentation and specification](https://microsoft.github.io/language-server-protocol/).

[^omp]: Oh My Pi. [Language server configuration](https://github.com/can1357/oh-my-pi/blob/main/docs/lsp-config.md).

[^pi]: Sam Foy. [Pi LSP extension](https://github.com/samfoy/pi-lsp-extension). GitHub repository.

[^claude-code]: Anthropic. [Extend Claude Code: Code intelligence](https://code.claude.com/docs/en/features-overview).

[^spannercg-codelab]: Google. [Accelerate AI coding agents with Spanner Code Graphs](https://codelabs.developers.google.com/spannercg-code-graphs-ai-agents). Google Codelabs.

[^spanner-paths]: Google Cloud. [Spanner Graph queries overview](https://docs.cloud.google.com/spanner/docs/graph/queries-overview).
