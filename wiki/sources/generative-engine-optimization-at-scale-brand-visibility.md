---
type: source
source_type: article
title: >-
  Generative Engine Optimization at Scale: Measuring Brand Visibility Across AI
  Search Engines
authors:
  - Pratyush Kumar
source_url: >-
  pdf://Generative Engine Optimization at Scale - Measuring Brand Visibility
  Across AI Search Engines.pdf
accessed: '2026-06-18'
tags:
  - generative-engine-optimization
  - ai-search
  - brand-visibility
  - seo
  - llm-citation
---

## Abstract

This paper introduces a large-scale empirical baseline for Generative Engine Optimization (GEO) — the practice of measuring and improving how AI search engines represent, cite, and recommend brands. Drawing on 102,025 prompt responses across 102 brands tracked on the Ranqo platform (March–May 2026), the authors quantify a sharp three-tier brand-stature visibility ladder: global household names appear in 73% of unbranded AI answers, established mid-market brands in 44%, and niche or small brands in just 11%, with roughly 30 percentage points separating each tier. The study further finds that 78% of AI citations point at corporate/third-party brand pages (not the brand's own domain), that the ranked "best-of" listicle is the single most-cited content format (~21% of all citations), and that sentiment is 6.7× noisier than brand mention as a measurement signal. The paper is both a measurement study and a research agenda, closing with seven v1.1 protocols — including a planned RCT — to test whether specific interventions can causally lift AI visibility.

## TL;DR

- Brand stature is the dominant determinant of day-1 AI visibility: Tier 1 brands appear in 73% of unbranded answers, Tier 2 in 44%, Tier 3 in just 11% — a ~30-point gap at each step.
- AI engines overwhelmingly cite third-party corporate pages (75%) over a brand's own domain (2.9%); among non-corporate sources, YouTube leads, ahead of Reddit and Wikipedia.
- Sentiment is 6.7× noisier than brand mention, and AI engines almost never settle into a consistently negative characterization of a tracked brand.

## Key claims

- **Brand-stature ladder:** On first tracking run, unbranded category visibility is 73% (Tier 1), 44% (Tier 2), and 11% (Tier 3), with all pairwise differences statistically significant (Kruskal–Wallis H = 38.32, p = 4.78×10⁻⁹; all Cohen's d > 0.8).
- **Day-1 recognition:** Branded prompts (naming the brand) achieve 94–100% mention rates across all engines immediately; unbranded prompts yield only 12–52%, with [[perplexity]] at 23.9% and Claude at 51.5% (the latter skewed by a higher-stature cohort).
- **Mention determinism:** 77.5% of (brand, prompt, engine) cells are strictly always- or never-mentioned; only 6.8% flip between runs, making a single tracking run a reliable classifier for the majority of cells.
- **Source composition:** 75.2% of 149,912 citations point to third-party corporate pages; the brand's own domain accounts for only 2.9%; YouTube (4.2%) is the leading non-corporate source, ahead of editorial media (3.8%), Reddit (3.3%), and Wikipedia (2.6%).
- **Listicle dominance:** Ranked "best-X" listicles are the single most-cited content format at 35.7% of content citations (~21% of all citations); a single listicle page can surface a brand across many different prompts.
- **Sentiment noise:** Sentiment flips across runs in 45.5% of cells vs. 6.8% for mention — a 6.7× noise gap — and no cell ever settles into a consistently negative pattern (0.0% always-negative).
- **Flat-to-declining trajectories without intervention:** Unbranded visibility drifts down on [[perplexity]] (−0.76%/run) and ChatGPT (−1.34%/run) but holds flat on Gemini, Claude, and Grok for brands that take no active optimization steps.
- **Matthew effect in citations:** Consistent with Algaba et al. (2025), already-cited domains attract disproportionately more citations, reinforcing the structural disadvantage of smaller brands with limited web presence.

## Key passages

> "The very first visibility runs form a clear three-tier brand-stature ladder: global household names such as Stripe and Nike appear in 73% of relevant AI answers on their first tracking run; established mid-market and regional brands such as Olipop and Klaviyo appear in 44%; niche and small brands in just 11% — each tier about 30 percentage points below the last."

> "Only 2.9% of citations point at the brand's own domain, while 75.2% point at other companies in the same space… AI engines preferentially construct 'alternatives' answers, and in those answers the dominant source is a set of peer-brand product pages, not the user's own site."

> "The listicle is also the highest-leverage page a brand can target: once a ranked list includes the brand, that single page becomes a source the engines reuse across many different prompts, and such lists appear on media sites, blogs, and review sites alike."

> "The flipping rate is 45.5% for sentiment and 6.8% for mention… Sentiment is therefore 6.7× noisier than mention at the same observational level. Operationally, sentiment-weighted scores need a much larger denominator (we use ≥ 10 prompts per platform per brand) before they stabilize."

> "On unbranded prompts, AI surfacing is near-binary: 77.5% of cells are strictly always- or never-mentioned and 93.2% sit outside the volatile 30–70% band, with only 6.8% flipping. A cell is usually never mentioned (63.2%) or always mentioned (14.3%), closer to a fixed property of the (brand, prompt, engine) cell than a coin-flip."

> "The payoff from gaming an engine is short-lived and tends to reverse on the next model update, whereas genuine content-quality work survives those updates. That is the only kind of optimization this paper endorses."

## Related

- [[perplexity]]
- [[companies/anthropic]]
- [[companies/openai]]
- [[companies/google]]
- [[companies/salesforce]]
- [[companies/reddit]]
- [[Generative Engine Optimization]]
- [[Answer Engine Optimization]]
- [[AI Search Visibility]]
- [[Share of Voice]]
- [[E-E-A-T]]
- [[Matthew Effect in Citation]]
- [[Large Language Models]]
- [[Brand Stature Visibility Ladder]]
- [[Listicle Citation Format]]
- [[C-SEO Bench]]
- [[Princeton GEO Study]]
- [[Ranqo]]
