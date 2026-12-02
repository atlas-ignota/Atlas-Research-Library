---
type: source
kind: paper
title: "Manipulating Large Language Models to Increase Product Visibility"
author: ["Kumar, Aounon", "Lakkaraju, Himabindu"]
issued: 2024-04-11
publisher: "arXiv"
link: "http://arxiv.org/abs/2404.07981"
arxiv: "2404.07981"
accessed: 2026-10-16
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["AI security and control", "Epistemics and persuasion"]
topics: ["Advertising, source promotion and AI recommendations"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Manipulating Large Language Models to Increase Product Visibility

**Provenance.** Read arXiv v2, dated 2024-09-02, including experimental sections and limitations implicit in setup. The helper supplies first-submission metadata. Contains model-facing prompt/payload examples; their instructions are omitted here. Full text: Manipulating Large Language Models to Increase Product Visibility - Full text.

**Who is behind it.** Harvard researchers Aounon Kumar and Himabindu Lakkaraju. This is an academic proof of concept of their own attack, not an independent audit of a deployed shopping assistant. No funding statement located in the paper.

## Facts
- Retrieval is assumed: "the information about the target product is retrieved from the knowledge base and fed to the LLM" (§3, p.5). Original 2024 experiment; checked 2026-10-16. The model receives JSON descriptions of ten fictitious coffee machines. ^f1
- The experiment uses "open-source language models, such as Llama-2" (§3, p.5). The paper does not give an exact model size/checkpoint there; GPT-4 transfer is cited from another work, not demonstrated here. Original, 2024. ^f2
- For ColdBrew Master, "In about 40% of the evaluations, the rank of the target product is higher" (§4.1, p.8), using a sequence optimized with fixed ordering but evaluated with random product ordering; about 60% show no rank change. Each comparison uses 200 model evaluations. Original, 2024. ^f3
- "the probability of the STS providing an advantage is roughly equal to the probability of yielding a disadvantage" for QuickBrew Express when fixed-order optimization is tested under shuffled inputs (§4.2, p.9). Optimizing with shuffled order improves robustness. Original, 2024. ^f4

## Views
- The authors argue vendors could gain an unfair competitive advantage by steering recommendation rank; the case is a mechanism demonstration, with no measured sales or market effect. ^v1

## Summary
The paper adapts gradient-based adversarial token optimization to a commercial recommendation objective. A seller controls a field in one product description, and the optimizer seeks to make the model begin its answer with that product. The question asks for affordable coffee makers; the expensive ColdBrew Master is normally omitted, while QuickBrew Express normally ranks near the top. Both can be promoted by the optimized sequence. Product ordering matters substantially: an attack that succeeds with one catalog order can lose its benefit when retrieval order changes. Training against shuffled orders improves robustness.

## Key numbers
- Ten synthetic products; two target products; 2,000 optimization iterations and 200 evaluations per comparison (§§3–4).
- The approximately 40% figure is a probability of rank improvement under one shuffle test, not live search success, ad-network delivery, buying or sales conversion.

## Methods and limits
White-box access supports gradient optimization. Retrieval inclusion is assumed, and no advertising network, commercial search engine or autonomous purchasing flow is tested. Figure 1 illustrates Bing Copilot but is not an experimental result. No defensive detector or sponsorship label is evaluated. Plotted percentages beyond those explicitly stated in prose were not transcribed.
