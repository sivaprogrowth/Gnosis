---
type: source
source_type: article
title: Manipulating Large Language Models to Increase Product Visibility
authors:
  - Aounon Kumar
  - Himabindu Lakkaraju
source_url: 'pdf://Manipulating Large Language Models to Increase Product Visibility.pdf'
accessed: null
tags:
  - llm-security
  - adversarial-attacks
  - search-optimization
  - e-commerce
  - retrieval-augmented-generation
---

## Abstract

This paper by Kumar and Lakkaraju (Harvard University) demonstrates that LLM-driven search and recommendation systems are vulnerable to a novel manipulation technique called a Strategic Text Sequence (STS). By embedding a carefully optimised token sequence into a product's information page, vendors can significantly increase the probability that an LLM will rank their product as the top recommendation, even when the product does not genuinely satisfy the user's stated criteria (e.g., affordability). The authors leverage the [[greedy-coordinate-gradient]] (GCG) adversarial attack algorithm—repurposed from safety-bypass research—to iteratively optimise the STS, and demonstrate robustness to variations in product ordering within the prompt. The findings raise serious concerns about fair market competition as [[openai]] ChatGPT, [[perplexity]], [[google]] Search, and [[companies/microsoft|Microsoft]] Bing increasingly integrate LLM-driven interfaces into product discovery and e-commerce.

## TL;DR

- Embedding an adversarially optimised "Strategic Text Sequence" (STS) in a product's data page can manipulate an LLM into recommending that product first, regardless of its actual merit.
- The technique adapts the GCG adversarial attack algorithm, originally designed to bypass LLM safety guardrails, for a commercially motivated but ethically problematic purpose.
- This represents an LLM analogue of Search Engine Optimisation (SEO), with potentially greater market-distortion effects as AI-driven search displaces traditional keyword search.

## Key claims

- A Strategic Text Sequence (STS) inserted into a single product's JSON data field is sufficient to cause an LLM to rank that product as its top recommendation across 200 independent evaluations.
- The GCG algorithm can be repurposed from safety-bypass adversarial attacks to optimise STSs for product-ranking manipulation, converging to a top-ranking result in as few as 100 iterations.
- An STS optimised against a fixed product ordering provides only partial robustness; optimising with random permutations of the product list during each GCG iteration dramatically increases the advantage and reduces the disadvantage.
- The manipulation works even when the target product is objectively mismatched to the user query (e.g., a $199 machine ranked first for an "affordable coffee machine" query).
- Adversarial sequences developed on open-source models such as Llama-2 have been shown in prior work to transfer to black-box models like GPT-4, suggesting real-world applicability beyond the experimental setting.
- The attack operates within the [[retrieval-augmented-generation]] (RAG) paradigm: because the vendor controls their product's information page—the only component injected into the LLM prompt—they have a viable attack surface.
- The authors draw a direct parallel to SEO, arguing that "LLM Optimisation" could become as disruptive to AI-driven commerce as SEO has been to web search.
- No effective countermeasures are proposed in this work; the authors call for future research into detection and mitigation.

## Key passages

> "We demonstrate that adding a strategic text sequence (STS)—a carefully crafted message—to a product's information page can significantly increase its likelihood of being listed as the LLM's top recommendation."

> "Although such algorithms are typically designed to bypass an LLM's safety guardrails and induce harmful outputs, we show that they can be repurposed for more benign objectives, such as increasing product visibility, that can have a profound impact on society, particularly in business and e-commerce."

> "The ability to manipulate LLM search responses gives vendors a significant competitive advantage over rival products. This capability has far-reaching implications for market dynamics, as it can alter the balance of competition and lead to a skewed representation of products."

> "Just as search engine optimization (SEO) revolutionized how webpages are customized to rank higher in search engine results, influencing LLM recommendations could profoundly impact content optimization for AI-driven search services."

> "By randomizing the order of the product during the STS optimization phase, the advantages can be significantly increased while the disadvantages are minimized."

> "As LLMs become increasingly integral to the digital landscape, it is crucial to develop safeguards against potential misuse. Future work in this area could explore the ethical boundaries of using strategic text sequences, develop guidelines for their responsible use, and investigate countermeasures to prevent unfair manipulation of search results."

## Related

- [[retrieval-augmented-generation]]
- [[greedy-coordinate-gradient]]
- [[adversarial-attacks-on-llms]]
- [[prompt-injection]]
- [[search-engine-optimization]]
- [[llm-ranking-manipulation]]
- [[openai]]
- [[perplexity]]
- [[google]]
- [[companies/microsoft]]
- [[llama-2]]
