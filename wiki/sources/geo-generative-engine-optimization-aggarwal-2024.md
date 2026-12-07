---
type: source
source_type: article
title: "GEO: Generative Engine Optimization"
authors:
  - Pranjal Aggarwal
  - Vishvak Murahari
  - Tanmay Rajpurohit
  - Ashwin Kalyan
  - Karthik Narasimhan
  - Ameet Deshpande
published: "2024-08-25"
source_url: "pdf://2_GEO_Generative_Engine_Optimization_Aggarwal_2024.pdf"
accessed: null
tags:
  - generative-engines
  - search-optimization
  - llm
  - content-visibility
  - information-retrieval
---

## Abstract

This paper introduces Generative Engine Optimization (GEO), the first formal framework for helping website and content creators improve their visibility in AI-powered generative search engines (dubbed "generative engines," or GEs) such as BingChat, Google SGE, and [[perplexity|Perplexity.ai]]. Unlike traditional search engines that return ranked lists of links, generative engines synthesize multi-source responses via large language models, embedding citations inline and potentially bypassing the need for users to visit source websites — a disruption to the creator economy. The authors formalize generative engine architecture, define novel multi-dimensional impression metrics suited to this new paradigm, propose nine content optimization strategies, and release GEO-bench, a 10,000-query benchmark across 25 domains. Experiments show GEO methods can boost source visibility by up to 40%, with the strongest gains from adding statistics, quotations, and citations — and that traditional SEO techniques like keyword stuffing are largely ineffective in this new paradigm.

## TL;DR

- Generative engines (e.g., BingChat, [[perplexity]], Google SGE) synthesize LLM-grounded responses that reduce organic traffic to source websites, creating an urgent need for a new optimization discipline beyond classical SEO.
- GEO proposes nine content-modification strategies (e.g., Statistics Addition, Quotation Addition, Cite Sources) that increase source visibility by up to 40%, while keyword stuffing — the workhorse of traditional SEO — provides little to no benefit.
- Lower-ranked websites benefit disproportionately from GEO, suggesting the paradigm could democratize content visibility by reducing reliance on backlink counts and domain authority.

## Key claims

- Traditional SEO methods, especially keyword stuffing, do not transfer to generative engine settings because GEs use LLMs for nuanced text understanding rather than keyword matching.
- Visibility in GEs is inherently multi-dimensional; the paper proposes two primary metrics — Position-Adjusted Word Count and Subjective Impression (itself composed of seven sub-metrics evaluated via G-Eval) — to replace simple rank-based measures.
- The top-performing GEO strategies — Statistics Addition, Quotation Addition, and Cite Sources — achieve 30–40% relative improvement on Position-Adjusted Word Count and 15–30% on Subjective Impression in controlled experiments.
- Combining GEO strategies yields further gains: Fluency Optimization paired with Statistics Addition outperforms any single strategy by more than 5.5%.
- Domain-specificity matters: Authoritative tone works best for debate and history queries; Cite Sources excels for factual questions; Statistics Addition is most effective for Law & Government and Opinion queries.
- GEO methods transfer to real-world deployed engines: on [[perplexity]], Quotation Addition achieves a 22% improvement on Position-Adjusted Word Count and Statistics Addition achieves 37% on Subjective Impression.
- Lower-ranked (Rank-5) source websites see the most dramatic visibility gains — e.g., Cite Sources delivers a 115.1% increase for fifth-ranked sources — suggesting GEO could level the playing field between small creators and large corporations.
- The GEO-bench benchmark comprises 10,000 queries from nine sources (MS MARCO, ORCAS-1, Natural Questions, AllSouls, LIMA, Davinci-Debate, Perplexity.ai Discover, ELI5, GPT-4 Generated) across 25 domains, with 8K/1K/1K train/validation/test splits.

## Key passages

> "With millions of small businesses and individuals relying on online traffic and visibility for their livelihood, generative engines will significantly disrupt the creator economy. Further, the black-box and proprietary nature of generative engines makes it difficult for content creators to control and understand how their content is ingested and portrayed."

> "Unlike search engines, Generative Engines combine information from multiple sources in a single response. Factors such as length, uniqueness, and presentation of the cited website determine the true visibility of a citation."

> "While widely used for Search Engine Optimization, we find such methods [keyword stuffing] offer little to no improvement on generative engine's responses. This underscores the need for website owners to rethink optimization strategies for generative engines, as techniques effective in search engines may not translate to success in this new paradigm."

> "Lower-ranked websites, which typically struggle for visibility, benefit significantly more from GEO. This is because traditional search engines rely on multiple factors, such as the number of backlinks and domain presence, which are challenging for small creators to achieve. However, since Generative Engines utilize generative models conditioned on website content, factors such as backlink building should not disadvantage small creators."

> "The analysis demonstrates that the combination of Generative Engine Optimization methods can enhance performance, with the best combination (Fluency Optimization and Statistics Addition) outperforming any single GEO strategy by more than 5.5%."

> "Our work is the first to formalize the important and timely GEO paradigm, releasing algorithms and infrastructure (benchmarks, datasets, and metrics) to facilitate rapid progress in generative engines by the community."

## Related

- [[perplexity]]
- [[companies/google]]
- [[companies/openai]]
- [[companies/microsoft]]
- [[generative-engine-optimization]]
- [[search-engine-optimization]]
- [[retrieval-augmented-generation]]
- [[large-language-models]]
- [[g-eval]]
- [[geo-bench]]
- [[position-adjusted-word-count]]
- [[subjective-impression-metric]]
- [[content-visibility]]
- [[creator-economy]]
- [[hallucination-in-llms]]
- [[black-box-optimization]]
- [[gpt-3-5-turbo]]
- [[gpt-4]]
- [[ms-marco]]
- [[natural-questions-dataset]]
- [[eli5-dataset]]
- [[webgpt]]
- [[lima-dataset]]
