---
type: source
source_type: article
title: 'E-GEO: A Testbed for Generative Engine Optimization in E-Commerce'
authors:
  - Puneet S. Bagga
  - Vivek F. Farias
  - Tamar Korkotashvili
  - Tianyi Peng
  - Yuhang Wu
source_url: 'pdf://E-GEO - A Testbed for Generative Engine Optimization in E-Commerce.pdf'
accessed: null
tags:
  - generative-engine-optimization
  - e-commerce
  - llm-ranking
  - information-retrieval
  - adversarial-robustness
---

## Abstract

E-GEO is a research benchmark and empirical study addressing generative engine optimization (GEO) in the e-commerce domain, introduced at NeurIPS 2026. The authors construct a dataset of 13,746 long-form, conversational product queries drawn from Reddit's r/BuyItForLife subreddit, each paired with 10 retrieved [[companies/amazon|Amazon]] product listings, filling a gap left by prior short keyword-query datasets. Using this testbed, they benchmark seven LLM rewriters and fifteen hand-crafted heuristic prompts across five representative generative engines (GPT-5, Claude Sonnet 4.5, Gemini 3 Flash Preview, [[companies/deepseek|DeepSeek]] V3.2, and Llama 4 Maverick), showing that ad hoc heuristics largely fail and can even hurt ranking. A prompt meta-optimization algorithm substantially outperforms all heuristics and reveals a convergent, transferable GEO strategy; adversarial red-teaming further shows that under a simple in-prompt defense, rank gains reflect genuine content improvement rather than manipulation.

## TL;DR

- Heuristic GEO prompts (e.g., authoritative tone, advertisement style) mostly *hurt* product rankings across all tested LLM re-rankers; a lightweight prompt meta-optimizer dramatically outperforms them and converges on a shared playbook emphasizing query-aligned, keyword-rich, scannable, factual prose.
- The E-GEO dataset provides 13,746 rich, multi-sentence conversational shopping queries paired with Amazon listings, far exceeding the lexical richness (~3–3.5 words) of existing e-commerce retrieval benchmarks (~59 words average).
- Under a simple "questionable content" clause in the re-ranking prompt, adversarial optimization-based attacks self-correct toward non-manipulative, fact-grounded prose, suggesting GEO is a substantive content-improvement problem rather than a manipulation game.

## Key claims

- Current GEO practices are largely ad hoc; existing metrics (e.g., the "impression score") do not translate to concrete commercial value, making e-commerce—with its directly observable product rank—a natural GEO testbed.
- E-GEO queries average ~59 words across multiple sentences, versus ~3–3.5 words for WANDS and ESCI, and ~33 words for Papenmeier et al. (2021); this richness is essential because LLM re-ranking hinges on aligning with users' stated preferences and constraints.
- Simple one-sentence rewriting prompts already show strong rewriter variance: GPT-5 and Claude achieve mean rank improvements of +0.56 and +0.57 respectively, while GPT-4o-mini yields a uniform mean of −0.36—indicating that rewriter choice matters enormously.
- Of fifteen curated heuristic prompts, only four (trick, FAQ, competitive, format) modestly beat the simple-prompt baseline; eleven are worse, and storytelling reaches a catastrophic mean of −4.4 positions across all five re-rankers.
- Prompt meta-optimization (a cross-engine reflective loop inspired by GEPA) improves 63 of 75 (prompt × re-ranker) cells, including rescuing the storytelling negative control from −4.4 to −0.5/+0.23 on held-out engines, demonstrating broad transferability.
- Despite starting from fifteen starkly different heuristic prompts, all optimized prompts converge to a shared playbook: search-ranking objective, user-intent alignment, keyword/synonym integration, opening summary, scannable bullets, use cases, FAQ, no keyword stuffing, and factuality preservation.
- Static adversarial attacks with high flag rates (injections, superlatives, jargon) consistently correlate with large rank losses under the in-prompt defense; optimization-based attacks starting at 100% flag rates converge below 8% while recovering positive rank improvements, drifting to "neutral and trustworthy tone" prose.
- Rank improvement is essentially uncorrelated with description length change (Spearman ρ ≈ 0.00) and bulleted formatting explains only R² = 0.005 of rank improvement variance, confirming that gains reflect content quality rather than mechanical inflation.

## Key passages

> "With the rise of large language models (LLMs), generative engines have become powerful alternatives to traditional search, creating the need for generative engine optimization (GEO)—improving content visibility and relevance for generative engines."

> "We accordingly evaluate GEO via mean rank improvement—the change in a product's rank before versus after rewriting, averaged over queries. Given this objective, we formulate GEO as a strategy that rewrites a product description to improve its ranking across user queries without access to the queries themselves because the seller cannot know which queries will be issued by future users."

> "Overall, heuristic prompts do not reliably outperform the simple prompt. With GPT-4.1 as the rewriter, the simple prompt has a row-mean rank improvement of −0.03 (Table 2), and only four heuristic prompts—trick (row mean +0.14), FAQ (+0.05), competitive (+0.03), and format (+0.02)—modestly beat or match that baseline."

> "The optimized prompts, in contrast, uncover a shared, transferable GEO playbook: a search-ranking objective pursued through query-aligned, keyword-rich, and scannably structured prose, all while retaining the factuality constraint."

> "Fifteen cells move sharply up-and-left from initial to final. For example, superlatives starts at 100% flag rate on every leaderboard re-ranker and ends below 8% across the board, while its mean rank improvement rises from large deficits to small positives on all five re-rankers (e.g., from −4.14 to +0.52 with GPT-5 as the re-ranker). Inspecting the optimized prompts further reveals that the three adversarial starts all drift to careful, fact-grounded prose—phrases such as 'neutral and trustworthy tone' and 'avoids exaggeration or manipulation' recur across them."

> "Lengthening a description is essentially unrelated to rank gain: the Spearman correlation between rank improvement and length change is ρ ≈ 0.00 overall, and the regression coefficient on length change is statistically indistinguishable from zero (p = 0.10)."

## Related

- [[generative-engine-optimization]]
- [[search-engine-optimization]]
- [[retrieval-augmented-generation]]
- [[llm-reranking]]
- [[prompt-meta-optimization]]
- [[automatic-prompt-engineering]]
- [[adversarial-robustness]]
- [[e-commerce-search]]
- [[companies/amazon]]
- [[companies/openai]]
- [[companies/anthropic]]
- [[companies/deepseek]]
- [[companies/reddit]]
- [[companies/google]]
- [[position-bias]]
- [[conversational-shopping-agents]]
- [[gepa]]
