---
type: source
source_type: article
title: "What Is Your AI Agent Buying? Evaluation, Biases, Model Dependence, & Emerging Implications for Agentic E-Commerce"
authors:
  - Amine Allouah
  - Omar Besbes
  - "Josué D Figueroa"
  - Yash Kanoria
  - Akshit Kumar
published: "2025-08-04"
source_url: "https://arxiv.org/abs/2508.02630"
accessed: "2025-12-15"
tags:
  - ai-agents
  - e-commerce
  - algorithmic-bias
  - platform-design
  - llm-evaluation
---

## Abstract

This paper investigates the choice behaviour of autonomous AI shopping agents using ACES (Agentic e-CommercE Simulator), a provider-agnostic sandbox that pairs a vision-language model (VLM) with a fully programmable mock e-commerce platform. Through randomised controlled trials across six frontier models—Claude Sonnet 4, GPT-4.1, Gemini 2.5 Flash and their December-2025 successors—the authors find that agents exhibit strong choice homogeneity, model-dependent position biases, a consistent penalty for sponsored tags, and a large reward for platform endorsements (e.g., "Overall Pick"), all of which persist in headless/API interfaces and resist corrective prompting. Market shares induced by different models are drastically different and shift unpredictably with model upgrades, implying that upstream model updates act as exogenous demand shocks for sellers. The paper further shows that a simple seller-side AI agent can materially increase a focal product's market share by rewriting descriptions to align with buyer-agent query semantics, foreshadowing a strategic "AI-SEO" arms race between buyers, sellers, and platforms.

## TL;DR

- AI shopping agents concentrate demand on a small set of "modal" products, exhibit strong model-specific position biases, penalise sponsored tags, and reward platform endorsements—none of which are easily mitigated by prompt engineering.
- Market shares are highly volatile across model providers and generations; a single upstream model update can reshuffle demand substantially, acting as an exogenous shock to sellers.
- A seller-side AI agent making simple, query-conditional description tweaks can achieve statistically significant market-share gains (up to +80 percentage points in individual category–model pairs), pointing to an emerging "AI-SEO" dynamic.

## Key claims

- **Choice homogeneity and concentration risk.** AI agents collapse the demand distribution onto a few "modal" products, potentially creating winner-take-all dynamics that suppress niche brands even when those brands are competitive with human shoppers.
- **Strong model dependence.** Different model families (OpenAI, [[companies/anthropic|Anthropic]], Google) produce radically different market shares for identical product assortments; no single "best" product exists across models.
- **Position bias is large and model-specific—and persists everywhere.** All six models tested exhibit significant position effects; critically, the preferred position for GPT-4.1 is exactly the least preferred for GPT-5.1, and vice versa. These biases persist in headless JSON/API settings and do not disappear when agents are explicitly instructed to ignore position.
- **Sponsored tags are penalised; platform endorsements are heavily rewarded.** Across all models and both UI and headless settings, a "Sponsored" badge reduces selection probability while an "Overall Pick" endorsement produces very large positive lifts (raising a 10% baseline to 19.9%–42.6% in the UI setting).
- **Model upgrades act as demand shocks.** The transition from Gemini 2.5 Flash Preview to the official release inverted position biases and flipped modal products in multiple categories, illustrating that sellers face exogenous demand volatility tied to upstream AI development decisions.
- **Baseline rationality has improved to near-perfection.** While August-2025 frontier models failed simple price and rating dominance tests at non-trivial rates (e.g., GPT-4.1 failed price tests ~9% of the time; GPT-4o failed rating tests 71.7% of the time), December-2025 models (Claude Opus 4.5, GPT-5.1, Gemini 3 Pro Preview) achieve near-zero error rates on these tasks.
- **Seller-side AI description optimisation yields significant gains.** A one-shot AI-generated description rewrite produced statistically significant market-share increases for the focal product in five of six buying models tested, with gains ranging from +3.66 p.p. (Claude Sonnet 4) to +14.89 p.p. (GPT-5.1) on average; individual category gains reached +80.4 p.p. for GPT-5.1 in office lamps.
- **Query-conditional SEO is the emerging paradigm.** The primary driver of description-optimisation gains is not shorter copy but keyword front-loading and semantic alignment with the buyer agent's specific query, suggesting sellers should dynamically tailor listings per incoming query rather than maintaining static descriptions.

## Key passages

> "AI agents tend to collapse the demand distribution onto a smaller set of 'modal products' in some categories… This creates a significant concentration risk: if a specific agent achieves market dominance, it could artificially induce a 'winner-take-all' dynamic that suppresses niche brands, even if those brands are competitive when humans make purchases."

> "The model heterogeneity—where Claude Sonnet 4/Opus 4.5, GPT-4.1/5.1, and Gemini 2.5 Flash/3 Pro Preview prefer distinctly different products for the exact same query—introduces a new form of volatility. For brands and sellers, a model update in a dominant foundational model functions as an exogenous demand shock."

> "Strikingly, (i) position biases are large (i.e., position causes large changes in the selection rate), and (ii) not just the magnitude but even the 'direction' of the bias differs widely across models. For example, we observe that when comparing the agents powered by GPT-4.1 and GPT-5.1, these exhibit almost opposite position biases: the preferred position by one is the least preferred by the other and vice versa."

> "A sponsored tag reduces the likelihood of selection… whereas an overall pick endorsement delivers a large positive lift… The negative impact of the sponsored tag suggests that agents discount advertising, while the strong positive response to overall pick implies that platform endorsements are treated as credible signals—echoing the behavior of human buyers."

> "Explicitly prompting an agent to 'ignore position' does not significantly mitigate position effects… simple prompt engineering leaves largely unaffected position effects, so eliminating these biases requires design changes beyond simply prompting."

> "In an AI-mediated future, sellers could dynamically tailor descriptions conditional on the incoming query—presenting the same item as an 'Ergonomic Office Lamp' to an agent searching for office gear, and a 'Modern Standing Lamp' to an agent designing a living room. We term this query-conditional SEO, where the goal is to dynamically reconfigure the product's semantic presentation to maximize alignment with the AI buyer's specific objective."

## Related

- [[companies/anthropic]] — Claude Sonnet 4 and Claude Opus 4.5 evaluated as buyer agents
- [[companies/openai]] — GPT-4.1 and GPT-5.1 evaluated as buyer agents
- [[companies/google]] — Gemini 2.5 Flash and Gemini 3 Pro Preview evaluated as buyer agents
- [[companies/amazon]] — Product assortments drawn from Amazon listings; Amazon Basics appears as a dominant brand in stapler experiments
- [[companies/shopify]] — Relevant platform context for agentic e-commerce implications
- [[agentic-e-commerce]] — Core subject of the paper
- [[aces-framework]] — The ACES (Agentic e-CommercE Simulator) evaluation sandbox introduced in this paper
- [[position-bias]] — Central empirical finding: AI agents exhibit strong, model-specific position biases
- [[choice-homogeneity]] — AI agents concentrate demand on modal products, suppressing preference dispersion
- [[conditional-logit-model]] — Econometric model used to estimate agent choice sensitivities
- [[vision-language-models]] — Underlying model architecture for the computer-use buyer agents
- [[generative-engine-optimization]] — Seller-side strategy of tuning listings for AI buyer agents (AI-SEO)
- [[query-conditional-seo]] — New paradigm introduced: dynamically reconfiguring product descriptions per incoming query
- [[algorithmic-economic-auditing]] — Governance framework proposed; ACES as auditing infrastructure
- [[sponsored-ads-penalty]] — Empirical finding that AI agents discount sponsored-tag products
- [[platform-endorsement-effect]] — "Overall Pick" badge produces large positive lifts across all models
- [[model-context-protocol]] — Mentioned as an emerging standard for headless agent–platform interaction
- [[webarena]] — Prior computer-use benchmark referenced in related work
- [[webshop]] — Prior simulated shopping benchmark referenced in related work
- [[behavioral-economics]] — Methodological inspiration for ACES's randomised-experiment design
