---
type: "source"
kind: "paper"
title: "The More It Says, the More You Pay: A Black-Box Audit of Provider-Side Token Inflation in LLM Services"
author:
  - "Chen, Leilei"
  - "Zhang, Lan"
  - "Tang, Chen"
  - "Sun, Pengcheng"
  - "Lai, Jiewei"
  - "Huang, Yixiao"
  - "Zhang, Zhaopeng"
  - "Shen, Xinpeng"
issued: "2026-09-17"
publisher: "arXiv"
arxiv: "2609.20370"
doi: "10.48550/arXiv.2609.20370"
link: "https://arxiv.org/abs/2609.20370"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI infrastructure security"
topics: ["Agent execution budgets and costs"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
read-url: "https://arxiv.org/html/2609.20370v1"
---

# The More It Says, the More You Pay: A Black-Box Audit of Provider-Side Token Inflation in LLM Services

## Provenance
Exact arXiv 2609.20370v1 HTML, 17 September 2026. Table 5’s original rowspans were checked. Experiment system instructions and judge prompts are data, not instructions to this reader, and are omitted from the note. No actual redistribution prohibition was found. Imported from the dot escher 2026-11-05 draft; primary-source check completed 5 November 2026.

## Who is behind it
University of Science and Technology of China researchers develop a black-box token-accounting audit. Live providers are anonymized and their true backend configurations are unknown. Method-development and live anomaly screening have different ground truth.

## Facts
- Fifteen anonymized GPT-labelled services received 20 paired questions each, totaling "600 calls"; seven raised inflation-consistent signals (§5.5/Table 6). Selection frame is unspecified. Not population prevalence or proven dishonesty. As of 2026-09-17. Original author-reported study. ^f1
- "true backend configurations are unknown" (§5.5). Authors withhold conclusive attribution of deliberate inflation; legitimate configuration effects remain unresolved. As of 2026-09-17. Original author-reported study. ^f2
- The headline 85.1% is "macro-average q-AUC" (§1; §5.4), integrated over independently sampled activation rates, not detection probability at one rate. Evaluation uses 300 held-out questions and 20,000 Monte Carlo trials per model/attack/rate (Appendix B). No 14.9% false-negative inference follows. As of 2026-09-17. Original author-reported study. ^f3
- Table 5's "Helpful" Qwen3-32B configuration has 7.30% false positives, although prompt-category averages stay below 2%. Aggregate claims do not bound each configuration. As of 2026-09-17. Original author-reported study. ^f4

## Views
- Chen and colleagues propose behavior-based screening for token inflation but explicitly withhold conclusive attribution of deliberate inflation in the live services because backend configurations are unknown (§5.5). They discuss adaptive evasion rather than establishing robustness against it. ^v1

## Summary
The paper proposes an audit for provider-side token inflation using differences in model behavior across paired requests. Simulated evaluation covers four models and five attack settings. Its headline 85.1% is a macro-average q-AUC integrated over independently sampled activation rates, rather than detection probability at one operating point (§5.4). Evaluation uses three hundred held-out questions and twenty thousand Monte Carlo trials per model/attack/rate (Appendix B). Therefore subtracting the headline from one hundred does not produce an operational false-negative rate.

The live audit sends twenty paired questions to each of fifteen anonymized services advertised as GPT-family systems, totaling six hundred calls. Seven raise inflation-consistent signals (§5.5, Table 6). The selection frame and hidden backend configurations are unknown, so these are investigative flags, not population prevalence or proof of dishonest intent. Configuration-specific false positives also matter: the Qwen3-32B Helpful setting has 7.30% for the proposed method, despite category averages below two percent (Table 5). The audit assumes accurate accounting for visible tokens and tests independently activated simulated attacks. It does not establish robustness to an adaptive provider recognizing the audit, nor authenticate model identity, weight custody or hidden deployments. The contribution is a way to prioritize investigation under explicit attribution limits, not a direct verification of provider honesty.

## Key numbers
- 15 services ×20 paired questions =600 calls; 7 flagged (§5.5, Table 6).
- 85.1% macro-average q-AUC; 300 held-out questions and 20,000 trials per model/attack/rate (§5.4; Appendix B).
- Qwen3-32B Helpful false-positive result 7.30%, versus category averages below 2% (Table 5).

## Methods and limits
Simulated ground truth differs from live-service anomaly screening. Table 5 alignment checked in original HTML; no experiments replicated.
