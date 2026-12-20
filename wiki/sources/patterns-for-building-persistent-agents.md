---
type: source
source_type: article
title: Patterns for building persistent agents
source_url: 'https://x.com/ndrezn/status/2134335659980521886'
accessed: '2025-07-19'
tags:
  - ai-agents
  - persistent-agents
  - agent-architecture
  - langchain
  - multi-agent
---

## Abstract

This article, published via [[companies/langchain|LangChain]]'s blog and cross-posted to X, introduces six composable primitives for building **persistent agents** — agents that remain active across workspaces (e.g., Slack), manage long-horizon tasks, run on a schedule, and communicate proactively rather than reactively. The primitives — Watch mode, Goals, Skills, Heartbeat, Dreaming, and Agent Swarms — are implemented through LangSmith Managed Agents and are designed to be combined to create agents that behave like always-on collaborators. The piece argues that standard request-response agents are limiting because users cannot discover their capabilities and must constantly supply input, and that persistent patterns address these shortcomings. It also candidly notes that some of these patterns are still evolving as context windows grow and retrieval methods improve.

## TL;DR

- Persistent agents use six composable primitives — Watch mode, Goals, Skills, Heartbeat, Dreaming, and Agent Swarms — to stay active, proactive, and contextually aware across long time horizons.
- Each primitive maps to a concrete implementation pattern in [[companies/langchain|LangChain]]'s LangSmith Managed Agents framework, including code snippets for scheduling, memory, and subagent delegation.
- Key open questions remain: will subagents become obsolete as context windows grow, and how proactive should an always-on agent be before it becomes noise?

## Key claims

- Standard request-response agents are limiting because users cannot discover what they can do and must constantly interrupt their own workflows to supply input.
- **Watch mode** lets an agent monitor every message in a Slack channel and self-select when to respond, using a `[quiet]` token to suppress unnecessary replies.
- **Goals** are long-horizon tasks stored as structured memory files, advanced incrementally via scheduled heartbeats rather than continuous polling.
- **Skills** (playbooks) are shared, versioned recurring workflows deployed alongside an agent; individual users opt into them without forking personalised copies that then diverge.
- **Heartbeats** are periodic scheduled runs (e.g., hourly) provisioned automatically via middleware on a user's first interaction, keeping agents proactive without depending on the model to remember to set them up.
- **Dreaming** consolidates incremental in-session notes into long-term memory through a nightly consolidation job, keeping memory cheap and coherent without scanning full conversation traces.
- **Agent swarms** allow an orchestrator agent to delegate to async subagents (researcher, reviewer, fork/clone) so the main agent can keep responding to users while background work runs in parallel.
- Attention budgeting is a first-class concern: the article recommends hard limits such as at most one unsolicited proactive offer per 24 hours, with a 7-day cooldown if an offer goes unanswered.

## Key passages

> Working with agents can be an infuriating experience. For both well-versed users and novices, it's nearly impossible to realize what an agent can do beyond workflows you've familiarized yourself with.

> An agent that never sleeps can easily become an agent that never stops talking. It's important to configure agent outreach with a budget.

> Heartbeats make agents inherently proactive: offering to prepare a draft the person mentioned, researching a decision they're facing, suggesting a playbook, or bringing them into a conversation they may have missed.

> Dreaming is a way of improving agent memory by storing summarized, relevant context from a long horizon of agent conversations into a secure store.

> Will subagents be gone with the wind as context windows expand? Can we improve context retrieval with semantic search at every turn rather than dreaming? How proactive should an always-on agent be before it becomes noise?

> Early agentic patterns, like prompt chaining, routing, and parallelization have been implemented as built-ins or recommended as middleware: The way we recommend pattern design is a constantly evolving surface area.

## Related

- [[companies/langchain]]
- [[persistent-agents]]
- [[agent-memory]]
- [[agent-swarms]]
- [[multi-agent-systems]]
- [[context-engineering]]
- [[heartbeat-scheduling]]
- [[agentic-patterns]]
- [[companies/anthropic]]
- [[langsmith-managed-agents]]
- [[watch-mode-agents]]
- [[dreaming-consolidation]]
- [[goal-engineering]]
