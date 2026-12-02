---
type: source
kind: paper
title: "One Probe Won't Catch Them All: Towards Targeted Deception Detection"
author: ["Natarajan, Vikram", "Jain, Devina", "Arora, Shivam", "Golechha, Satvik", "Bloom, Joseph"]
issued: 2026-02-01
publisher: "arXiv"
link: "https://arxiv.org/abs/2602.01425"
arxiv: "2602.01425"
accessed: 2026-10-19
tier: 2
areas: ["AI infrastructure security"]
topics: ["Activation probes for deception and misuse"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# One Probe Won't Catch Them All: Towards Targeted Deception Detection

**Provenance.** LASR/AISI-linked primary study following Apollo's instructed-pair method. Parallel reader read v1, titled **Building Better Deception Probes Using Targeted Instruction Pairs**; parent checked current arXiv v2 (June 18, 2026), its revised abstract, methods, main comparisons and limitations. Same arXiv work; current record lists ICML 2026/PMLR 306. Bibliography helper matched the revised title and returned `retracted: false`.

**Who is behind it.** Natarajan, Jain, Arora, Golechha and Bloom; conducted through LASR Labs with safety-research affiliations. Their proposed threat-specific probe taxonomy is evaluated chiefly on Gemma-2-9B-IT, with a limited second-model replication.

## Facts

- The main taxonomy tests use "Gemma 2 9B IT" at layer 20, on-policy responses at temperature 1 (§3.1). The v2 adds a Llama-3.3-70B-Instruct replication of the variance analysis only, not the full taxonomy-performance study (§8). Original June 2026 revision. ^f1
- Across 2,000 probe configurations, "system prompt design explains 70.6% of performance variance" (§1.1; Figure 1). This is variation in experimental AUC, not the fraction of deception explained or detected. Original Gemma result. ^f2
- Across ten deception datasets, mean AUC is .689 for the baseline, .721 for the validation-selected single Best Average probe, and .797 for the post-hoc Best Taxonomy oracle (Figure 3, §5.1). For the oracle, "we simply run all probes and report the best-performing one" (§3.3). The single-probe validation set contains 150 balanced examples from three datasets. Original v2 comparison; .797 is not a universal held-out detector's performance. ^f3
- The taxonomy oracle improves MASK-known-facts AUC from .374 to .697, while Convincing Game changes .984 to .985 (§5.1). Exact source comparison "0.374 → 0.697". No operating-threshold detection/FPR pair is supplied for these gains. Original cross-dataset results; simulated pressure/role-play/QA, not production traffic. ^f4

## Views

- The authors recommend defining a threat model and matching instruction-pair training to it rather than expecting a universal deception direction (§§6–8). They acknowledge other prompt properties might explain apparent semantic specialization. ^v1

## Summary

This paper dissects a practical choice behind deceptively simple probes: the honest/deceptive instruction used to generate a direction. Prompt wording has far greater influence than the tested layer, factual dataset or token aggregation. A taxonomy of pressure, concealment and other forms of dishonesty yields a much better retrospective match to each evaluation dataset.

The revision makes selection limits especially clear. One probe selected on a separate validation set provides a modest mean AUC increase; the larger gain comes from choosing the best taxonomy probe after observing the target dataset. Synthetic tests suggest that advance knowledge of the deception type may recover some of this advantage, but the published oracle score is still a performance ceiling. Deployment recommendations and qualitative false-positive examples do not provide an operational false-alarm budget.

The evidence supports task-specific validation, while leaving agentic transfer, adversarial evasion and natural deployment ground truth unresolved. Apparent count inconsistencies in v1's dataset table were noticed by the reader; this note does not use those counts.

## Key numbers

- Baseline .689; held-out-selected single probe .721; post-hoc oracle .797 mean AUC (f3).
- Prompt choice explains 70.6% of configuration variance on Gemma (f2).

## Methods and limits

Logistic regression on instruction contrasts and factual completions; main performance results use one model/layer. Oracle selection, benchmark heterogeneity and missing fixed-threshold recall/FPR limit operational interpretation.
