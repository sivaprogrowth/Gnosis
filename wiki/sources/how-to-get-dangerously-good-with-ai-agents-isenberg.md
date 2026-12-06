---
type: source
source_type: article
title: 'How to get dangerously good with AI agents (Claude, Grok Bot, Gemini etc)'
authors:
  - Greg Isenberg
source_url: 'https://x.com/gregisenberg/status/2128546860163879229'
accessed: '2025-07-14'
tags:
  - ai-agents
  - productivity
  - prompting
  - workflow-automation
  - personal-knowledge-management
---

## Abstract

Greg Isenberg's practical guide argues that the gap between average and expert AI users is not the model itself but the system built around it: a structured briefing method, a persistent memory folder, reusable skill files, automated evaluation loops, and scheduled multi-agent pipelines. The guide walks through seven concrete components — from writing a brief like a new-hire onboarding doc to running self-improving agent loops overnight — each accompanied by copy-paste prompts and file templates. It is aimed at founders, job-seekers, and knowledge workers who want to move from ad-hoc chat sessions to a durable, compounding AI workflow. The central claim is that everything that makes agents effective is writable: taste, context, process, and quality standards can all be externalised into plain text files that persist across model upgrades.

## TL;DR

- The edge over other AI users comes from the *system around the model*: memory files, skill files, evals, and schedules — not from model choice alone.
- A `brain/` folder of plain-text files (identity, voice, decisions, projects) gives every agent session persistent context, eliminating repeated self-explanation.
- Automated evaluation loops (evals) let a skill file improve itself overnight without human intervention, compounding quality over time.

## Key claims

- Most users get a fraction of AI value because they rely on one-line prompts; a structured brief with Goal, Context, Done-looks-like, Avoid, and Check-your-work outperforms raw prompting dramatically.
- Asking the agent "up to five clarifying questions before it starts" surfaces gaps in the brief while they are still cheap to fix.
- A `brain/` memory folder (AGENTS.md, me.md, voice.md, facts.md, decisions.md, people/, projects/) read at the start of every session eliminates "context rot" across sessions.
- Skills are one-page plain-English instruction files for recurring jobs; they should include the *reason* behind each rule so the agent can generalise to unanticipated situations.
- Evals (automated tests with known-good examples, a pass/fail rubric, and a separate model as judge) are the mechanism that separates improving setups from stagnant ones.
- A self-improvement loop — agent edits only the skill file, runs the eval, keeps changes that raise the pass rate, reverts those that don't — was popularised by [[anthropic|Andrej Karpathy]] applying it to model training code and transfers directly to skill files.
- Running parallel agents (each in its own git worktree or cloud bot, with a reviewer on a different model) multiplies throughput without requiring proportionally more human review time.
- Scheduled routines (morning briefing, nightly review that proposes memory/skill updates) make the whole setup self-maintaining; the author calls the nightly proposal step "dreaming."
- Plain-text files for memory, skills, and evals are model-agnostic and survive tool/model transitions, making them a durable investment.

## Key passages

> "The people getting a real edge are using the same models but what they have is a setup around the model: a way of briefing it, a memory it can read, written instructions for the jobs they repeat, and a way to test whether any of it is working."

> "Before any task, read me.md, voice.md and facts.md. If the task names a person or a project, read their page too. Never delete anything in this folder. Add new facts with today's date. If two files disagree, tell me and ask which one is right. If you're unsure whether something is true, ask me instead of guessing."

> "An eval is a test for your agent. You give it a job where you already know what a great answer looks like, and you score what comes back. Then you change one thing about your setup, run the test again, and keep the change only if the score went up."

> "The setup is narrow on purpose. The agent may edit one file, which is the skill. It has one number to improve, which is the pass rate. It makes one change at a time, runs the eval, keeps the change if the number went up and undoes it if it didn't."

> "What strikes me is that every part of this guide is the same move. You take something that used to live only in your head, like what you want, what you know, how you do a job or what good looks like, and you write it down where an agent can read it."

> "Memory matters inside a single session too. The longer a session runs, the more old instructions, dead ends and tool output pile up in it, and the answers get worse. People call this context rot."

## Related

- [[anthropic]] — Claude Code and Claude models are the primary agent environment discussed
- [[companies/openai]] — OpenAI Codex mentioned as an alternative local agent tool
- [[companies/google]] — Gemini referenced in the article title as a comparable agent
- [[chat]] — contrasted with the structured agent setup the guide advocates
- [[ai-agent-briefing-template]] — the Goal/Context/Done-looks-like/Avoid/Check structure described in Part 1
- [[brain-memory-folder]] — the `brain/` plain-text persistent memory system
- [[skill-files]] — one-page plain-English instruction files for recurring agent tasks
- [[agent-evals]] — automated pass/fail test suites for agent skill quality
- [[context-rot]] — degradation of agent output quality over long sessions
- [[self-improving-agent-loop]] — the overnight skill-improvement loop attributed to Andrej Karpathy's approach
- [[multi-agent-parallelism]] — running several agents in separate git worktrees with a reviewer model
- [[agents-md]] — the special instruction file read by Claude Code and similar tools at session start
- [[mcp-protocol]] — Model Context Protocol mentioned as the standard for tool connectors
- [[andrej-karpathy]] — cited as populariser of the self-improving eval loop pattern
- [[grok-bot]] — the cloud-based agent tool described as the author's personal favourite
- [[obsidian]] — mentioned as a compatible reader for the brain/ folder
