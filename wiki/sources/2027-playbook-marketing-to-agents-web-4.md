---
type: source
source_type: article
title: >-
  The 2027 Playbook for Marketing to Agents: How to be ridiculously early to Web
  4.0
authors:
  - Rob Hoffman
source_url: 'https://x.com/robhoffman_/status/2133290842538279117'
accessed: 2025-07-14T00:00:00.000Z
tags:
  - agentic-web
  - ai-seo
  - agent-led-growth
  - technical-seo
  - content-strategy
---

## Abstract

This article presents a comprehensive tactical playbook for optimising websites and content to be discovered, read, and recommended by AI agents and answer engines in what the author terms "Web 4.0." Drawing on research from Peec AI — which analyses 100M+ AI chats and 80M+ web pages monthly — and the author's own agency experience with clients including beehiiv, ClickFunnels, and Automattic, the guide argues that bots and agents now constitute the majority of internet traffic yet 97% of sites remain unready for them. The playbook spans eight areas: technical access (robots.txt, server-side rendering, accessibility trees), bottom-of-funnel page architecture (~30 comparison/alternatives pages), agent-readable documentation (llms.txt, OpenAPI, MCP servers), on-page elements agents prioritise, "information gain" assets, agent-optimised writing style, programmatic freshness systems, and AI visibility tracking. The central thesis is that companies moving early to become "source loyal" to agents will capture an outsized growth wave before the approach becomes commoditised.

## TL;DR

- Bots and agents already make up most internet traffic, but 97% of websites are not technically readable by them — fixing this is the single biggest growth arbitrage available right now.
- Companies should build ~30 bottom-of-funnel pages (best/vs/alternatives/ICP/use-case) and optimise each with specific structural elements (comparison tables, schema markup, self-contained prose) so agents can retrieve and recommend them efficiently.
- Keeping pages programmatically fresh (every 30–90 days) with a single "system of record" source of truth file is essential, because ~50% of the URLs AI cites most were created or updated in the last 90 days.

## Key claims

- Bots and agents now account for more than half of the internet's traffic, yet research shows 97% of sites are not agent-ready.
- Most websites use JavaScript-rendered (client-side) components — script tags, div blocks — that AI crawlers cannot read because they do not execute JavaScript; pricing, proof, and product specs must be in raw HTML.
- An optimised robots.txt that explicitly allows indexing and retrieval bots ([[companies/openai]]'s OAI-SearchBot, [[companies/anthropic]]'s Claude-SearchBot, [[companies/perplexity]]'s PerplexityBot, [[companies/meta]]'s meta-webindexer) while rate-limiting training bots is essential for AI visibility.
- Agents make recommendations largely based on bottom-of-funnel pages — "best," "vs," and "alternatives" pages — and product pages account for roughly 25% of all citations for bottom-of-funnel searches.
- An llms.txt file has minimal direct citation impact (one Ahrefs study of 137,000 sites found 97% received zero traffic), but serves as a valuable internal "system of record" for programmatically keeping other pages accurate and consistent.
- Approximately 50% of URLs most cited by AI were created or updated within the last 90 days, making freshness one of the most important ranking signals on the agentic web.
- "Entity-rich writing" — using specific product and company names instead of pronouns like "this" or "that" — reduces token usage for agents and improves citation probability.
- NerdWallet, the 14th most cited domain on the internet, updates certain pages daily (including injecting the current date into titles and body copy), demonstrating the extreme advantage of programmatic freshness.

## Key passages

> Agent-led growth means getting agents to recommend your product, then set it up for the user, almost autonomously. For example, if you ask Meta Muse what newsletter platform to use, it will recommend our client, beehiiv, then offer to get you set up on the platform. Aside from the initial question, all the user has to do is respond "yes" to their agent. It's the most frictionless customer acquisition channel on earth.

> Roughly 50% of the URLs AI cites most were created or updated in the last 90 days. Makes sense: most software products ship changes every week, so a page older than 90 days is probably wrong somewhere. Being late is just as unhelpful as being wrong.

> Remember: if agents can't read it, they can't recommend it.

> The frontier AI labs are in a brand war for the hearts and minds of billions of people. Nothing erodes trust in an AI product faster than a wrong answer to an important question. So the labs build their agents to cite and recommend trusted sources. On the other hand, if your information is wrong, agents learn not to trust you, which means they won't cite or recommend you.

> Only about 3% of websites have optimized their website for agents. And they're going to ride a glorious wave of growth in 2027. The companies that move first earn "source loyalty": during a search, agents keep going back to the sites that gave them clean, consistent, trustworthy answers.

> Information gain simply means useful content that doesn't exist anywhere else on the internet. Without information gain, your content may be considered "thin." Thin pages are ignored by agents at best, and penalized by Search Engines at worst.

## Related

- [[companies/openai]]
- [[companies/anthropic]]
- [[companies/perplexity]]
- [[companies/meta]]
- [[companies/google]]
- [[companies/salesforce]]
- [[companies/semrush]]
- [[agent-led-growth]]
- [[agentic-web]]
- [[llms-txt]]
- [[information-gain]]
- [[robots-txt]]
- [[ai-visibility]]
- [[answer-engine-optimisation]]
- [[server-side-rendering]]
- [[accessibility-tree]]
- [[schema-markup]]
- [[source-loyalty]]
- [[mcp-server]]
- [[nerdwallet]]
- [[beehiiv]]
- [[peec-ai]]
