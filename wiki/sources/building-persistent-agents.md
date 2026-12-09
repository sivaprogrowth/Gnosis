---
type: source
source_type: article
title: Building Persistent Agents
source_url: 'https://www.langchain.com/blog/building-persistent-agents'
accessed: 2025-07-14T00:00:00.000Z
tags:
  - ai-agents
  - llm-engineering
  - agent-architecture
  - langchain
  - agentic-ai
---

## Abstract

This LangChain white paper introduces the concept of *persistent agents* — a new category of AI agents that work toward ongoing goals rather than one-off tasks, remain always-on by responding to events and self-scheduling, improve over time through structured memory, and operate across multiple users and surfaces. The paper argues that the hardest part of deploying such agents is managing their behavior across three lenses: **designed behavior** (harness and infrastructure), **observed behavior** (traces, evals, and analysis), and **governed behavior** (deterministic policies and identity boundaries). It presents LangChain's own tooling — [[Deep Agents]] (harness), [[LangSmith Agent Server]] (runtime), and [[LangSmith Managed Agents]] (bundled platform) — as purpose-built solutions for each layer. Real-world examples from companies such as Actively, Harmonic, and Hone illustrate each of the four defining pillars.

## TL;DR

- Persistent agents differ from prior agents by combining goal-orientation, always-on event-driven execution, continuous memory-based improvement, and multiplayer/multi-surface presence into one architecture.
- Reliable production deployment requires treating designed, observed, and governed behavior as a single connected system rather than separate concerns.
- LangChain's LangSmith platform (Deep Agents harness + Agent Server runtime + Managed Agents bundle) is positioned as an integrated solution for building, monitoring, and governing persistent agents.

## Key claims

- Persistent agents work toward **goals** (ongoing responsibilities with measurable targets) rather than bounded tasks that terminate on completion.
- Being **always-on** requires three sub-properties: event-driven triggering (real-world events, developer schedules, agent-set schedules), high availability via async subagents, and proactive self-scheduling via heartbeat or scheduler primitives.
- **Memory** is the primary mechanism by which persistent agents improve over time; it is sourced from seeds, feedback, outcomes, and in-session discovery, and is managed through a "dreaming" background process that compacts and updates memory files.
- **Multiplayer** agents must resolve per-message permission contexts dynamically, restricting tools to the intersection of the current user's permissions and the agent's own permissions.
- **Context engineering** — progressively disclosing tools, skills, and knowledge only when a task calls for them — is the central harness design challenge for persistent agents, since goals can span days and far exceed any single context window.
- **Durable execution** (checkpointing state outside the running process, comparable to what Temporal does for backend workflows) is essential so that agent work survives crashes, redeploys, and multi-day waits for human approval without losing progress.
- Governance must be **deterministic and external to the prompt**, enforced at the model boundary (LLM Gateway), tool boundary (Tool Gateway), and sandbox network egress — because a goal-directed agent can work around soft rules.
- [[Anthropic]]'s concept of splitting the "brain" from the "hands" (agent loop separated from code-execution sandbox) is cited as the standard pattern for safe persistent agent design, also adopted by [[companies/openai|OpenAI]] and LangChain's Deep Agents.

## Key passages

> For the past few years, most of the work of building agents has gone into getting a model to do a sufficient job at a given task. Models and harnesses are now good enough that we can push agents to do more: to work on loftier goals rather than one-off tasks.

> A goal specifies an outcome instead of an action. A goal is an ongoing responsibility instead of a bounded task.

> One way to manage this is *dreaming*, a scheduled background run that reads the agent's recent traces and updates its memory before the next run.

> You can't govern an agent you can't see. Agent Registry gives every agent a permanent ID, a named owner, and separate dev, staging, and production environments so test traffic never mixes with production.

> Making persistent agents reliable in production means treating **designed**, **observed**, and **governed** behavior as one connected system: Designing the right harness and durable infrastructure lets an agent run continuously across schedules, surfaces, and teammates. Observing its multi-day traces and delayed outcomes tells you whether its evolving memory is driving real progress or quiet drift, and feeds verified fixes back into the harness. Governing it outside the prompt, with scoped identities, isolated credentials, and hard policy boundaries, gives you the confidence to let it act when nobody is watching.

> An agent working toward a goal over days will live through crashes and redeploys along the way. Agent Server provides **durable execution** (the same pattern workflow engines like Temporal brought to long-running backend jobs), built directly into the agent runtime.

## Related

- [[Deep Agents]]
- [[LangSmith Agent Server]]
- [[LangSmith Managed Agents]]
- [[LangSmith Engine]]
- [[persistent agents]]
- [[ambient agents]]
- [[context engineering]]
- [[goal engineering]]
- [[durable execution]]
- [[reward hacking]]
- [[agent memory]]
- [[dreaming (agent memory)]]
- [[progressive disclosure (context management)]]
- [[double texting (agent runtime)]]
- [[multiplayer agents]]
- [[multi-surface agents]]
- [[agentic evals]]
- [[companies/anthropic]]
- [[companies/openai]]
- [[companies/meta]]
- [[companies/deepseek]]
- [[Actively]]
- [[Harmonic]]
- [[Hone]]
- [[Temporal (workflow engine)]]
- [[LangSmith]]
- [[tool calling]]
- [[reasoning models]]
- [[coding agents]]
