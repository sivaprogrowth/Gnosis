---
type: source
source_type: article
title: How Claude Code recommends developer tools
published: '2026-12-10'
source_url: 'https://www.tryprofound.com/blog/how-claude-code-recommends-developer-tools'
accessed: '2026-12-10'
tags:
  - coding-agents
  - developer-tools
  - ai-search
  - llm-recommendations
  - brand-visibility
---

## Abstract

This [[companies/profound|Profound]] research article examines how [[companies/anthropic|Anthropic]]'s Claude Code selects and recommends developer tools when autonomously writing code. Drawing on 2,877 controlled runs across 160 prompts and 4 software projects, the study finds that Claude Code relies primarily on its pre-trained knowledge rather than live web search, reads project files extensively before making recommendations, and is highly consistent — returning the same top product pick 98% of the time for a given prompt in a given project. The findings have direct implications for developer-tool brands seeking visibility in an era where AI coding agents, not human developers, increasingly make vendor choices.

## TL;DR

- Claude Code chooses developer tools from memory after reading the project, not from live web searches (web access occurred in only 3% of runs).
- Recommendations are extremely consistent: 98% of re-runs for the same prompt return the same top product pick.
- Brand visibility for developer tools now depends less on Answer Engine web citations and more on platform partnerships, marketplace listings, and what is already embedded in a project's stack.

## Key claims

- Over 70% of Claude Code's tool calls are file reads, lists, or searches — the agent learns about a project primarily by reading its existing code before making any vendor choice.
- Claude Code only accessed the web in 3% of runs, and in most of those cases had already named the product it intended to recommend before going online.
- When the agent did go online, it fetched pricing and documentation pages, suggesting web access is used to confirm details about an already-chosen product rather than to discover new ones.
- Recommendations are highly consistent: 98% of re-runs that recommended any product included that prompt's usual top pick, meaning one product captures nearly all recommendations for a given request in a given project.
- Whether Claude Code recommends at all depends heavily on prompt phrasing — 88% of non-recommending runs came from prompts that never produced a recommendation across any run.
- The agent cites vendor partnerships as a reason for its picks (e.g., choosing Neon or Upstash from the Vercel Marketplace, or choosing Voyage AI because [[companies/anthropic|Anthropic]] recommends it for embeddings).
- For developer-tool brands, platform marketplace presence and partner endorsements represent a faster route to agent recommendations than traditional SEO or Answer Engine optimisation.

## Key passages

> "The agent recommends from memory a product that fits the requirements it picks up from reading the project, including what the project's platform and vendors point it to."

> "Claude Code only accessed the web in 3% of our runs. In most of those runs, it had already named the product it went on to recommend before it went online."

> "When we reran the same prompt in the same project, 98% of the runs that recommended a product included that prompt's usual top pick."

> "In 69% of runs that recommended any product, the agent gave its own reason for the choice... The agent leans on a set of default vendors and most often justifies them by their features or simplicity."

> "Claude Code reads the project before it chooses, and it picks products that fit what it finds there: the platform the app runs on, the template it started from, and the vendors it already uses."

> "Brands can check this by asking the agent what it recalls about their product and its features. However, changing that memory is a longer-term effort."

## Related

- [[companies/profound]]
- [[companies/anthropic]]
- [[coding-agent-experience]]
- [[claude-code]]
- [[answer-engines]]
- [[ai-recommendations]]
- [[developer-tool-visibility]]
- [[vercel]]
- [[neon-database]]
- [[upstash]]
- [[voyage-ai]]
- [[llm-memory-vs-retrieval]]
- [[platform-marketplace-strategy]]
---
