---
type: source
kind: paper
title: "Before They Can Solve: Predicting Post-Training Coding-Agent Performance from Base Models"
author: ["Yu, Tan","Bukharin, Alexander","Bhardwaj, Khushi","Williams, Jennifer","Liu, Zirui","Li, Jonathan Lingjie","Singhal, Soumye","Jennings, Joseph","Satheesh, Sanjeev","Jain, Yash","Vaswani, Ashish","Srinivasan, Venkat Krishna","Papakipos, Matthew","Kim, Hyunwoo","Zhang, Jian","Kuchaiev, Oleksii","Kliegl, Markus","Patwary, Mostofa","Shoeybi, Mohammad","Catanzaro, Bryan","Cohen, Jonathan","Jiao, Jiantao"]
issued: "2026-10-07"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.10478"
arxiv: "2610.10478"
license: "arXiv.org perpetual non-exclusive license"
accessed: 2026-10-14
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["AI progress measurement and forecasting"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Before They Can Solve: Predicting Post-Training Coding-Agent Performance from Base Models

**Provenance.** NVIDIA/academic method-developer preprint; exact arXiv v1 HTML. Reading scope: Read abstract/introduction and targeted methodology, statistical protocol, bisection, SFT and continuation-budget passages; did not inspect code or all appendices.

**Who is behind it.** NVIDIA, University of Minnesota and UC Berkeley listed; authors assess their proposed base-checkpoint probes, with commercial capability-development interests.

## Facts

- Across ten checkpoints, DeepSWE decisive-action likelihood reaches Spearman 0.964 against post-trained SWE-bench Verified; coefficients are "descriptive point estimates" without bootstrap intervals (§4.2; Appendix C). (§4.2; Appendix C Statistical protocol; as of 2026-10-07; original source). ^f1
- Prefix-conditioned continuations start from successful-agent contexts and cap execution at "three generated steps" (Appendix J). (Appendix J, Forward budget; as of 2026-10-07; original source). ^f2

## Views

- Yu and colleagues propose verifier-certified trajectory probes to screen base checkpoints before expensive post-training; they explicitly describe controlled three-model results as a trend rather than precise estimate. ^v1

## Summary

The paper investigates whether evidence available at a base checkpoint can anticipate performance after post-training. It combines retrospective ranking with short continuations from successful-agent contexts. These probes are useful candidates for cheaper screening, but their design is more conditioned than an unrestricted coding task. Rank agreement on the observed checkpoints is distinct from calibrated forecasts for a new model family or a new training recipe.

Yu and colleagues propose verifier-certified trajectory probes to screen base checkpoints before expensive post-training; they explicitly describe controlled three-model results as a trend rather than precise estimate.

Library assessment based on the imported draft and sampled checks: Main comparisons mix laboratories' training recipes and harnesses; successful-trajectory selection and endpoint/context exclusions restrict coverage. Prefix performance depends on steering, prefilling and verifier quality. Same-benchmark 0.988 correlation is not held-out cross-domain evidence. Larger sampling budgets can reduce ranking agreement. Bisection can miss earlier transient successes if pass/fail reverses. An automated rubric labels APTBench defects; that is not independent human adjudication.

Ten retrospective base/post-trained pairs with differing labs/harnesses; three models share a controlled 1,000-step SFT recipe. Decisive-step discovery uses bisection assuming monotonicity. Verifiers and successful-prefix selection restrict interpretation.

Read abstract/introduction and targeted methodology, statistical protocol, bisection, SFT and continuation-budget passages; did not inspect code or all appendices.

## Key numbers

- Spearman 0.964 on held-out DeepSWE-derived likelihood (§4.2).

## Methods and limits

Ten retrospective base/post-trained pairs with differing labs/harnesses; three models share a controlled 1,000-step SFT recipe. Decisive-step discovery uses bisection assuming monotonicity. Verifiers and successful-prefix selection restrict interpretation.

## Source check

Two quoted draft facts were checked against the primary text. Retrospective rank agreement is not prospective calibrated capability prediction. Bisection does not exhaustively establish earliest passing step when verifier outcomes are nonmonotonic. Draft locates 0.964 at Table 7, but the correlation is directly supported in §4.2/Figure 2 and Appendix C; use those locators.

## Other versions and primary links

- [Primary version or supplement](https://arxiv.org/html/2610.10478v1)
