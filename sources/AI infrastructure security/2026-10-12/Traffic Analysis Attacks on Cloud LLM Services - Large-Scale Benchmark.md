---
type: source
kind: paper
title: "A Large-Scale Benchmark and Risk Assessment of Traffic Analysis Attacks on Cloud LLM Services"
author: ["Pouryousef, Shahrooz", "Lopez, Jesus", "Nowmi, Saeefa Rubaiyat", "Kamol, Md Mahmuduzzaman", "Hossain, Moinul", "Tran, Muoi", "Rahman, Mohammad Saidur"]
issued: 2026-09-25
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.31877"
doi: "10.48550/arXiv.2609.31877"
arxiv: "2609.31877"
accessed: 2026-10-12
license: "http://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["AI infrastructure security"]
topics: ["LLM fingerprinting, watermarking and lineage attribution"]
found-by: "codex-1"
written-by: "Codex (GPT-6; exact serving identifier not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
bib-checked: 2026-10-15
csl-type: preprint
---

# A Large-Scale Benchmark and Risk Assessment of Traffic Analysis Attacks on Cloud LLM Services

**Provenance.** New original benchmark preprint, read in [v1](https://arxiv.org/html/2609.31877v1), especially scope, environment, results and countermeasure discussion. [Associated code/data](https://github.com/IQSeC-Lab/AI-Traffic-Analysis) is linked by the paper. The arXiv DOI is marked pending registration.

**Who is behind it.** Researchers at Chalmers, UT El Paso, Old Dominion and George Mason. The purpose is privacy-leakage measurement. Results are not independent verification of a provider-neutral rogue-model detection system.

## Facts

- The all-feature classifier reaches 95.67±0.70% over five prompt-grouped folds (Table I), whereas the abstract reports 97.7% balanced accuracy. The protocol is a "supervised closed-world setting" (§III-B), with labeled reference traces and correctly segmented interactions. As of 2026-09-25; original results, with distinct reported quantities left unreconciled. ^f1
- Prompt reformulation lowers a separate 93.2% baseline to 69.5% (Figure 9, §V-C1). Quote: "four prompt-grouped folds" (Figure 9 caption). As of v1; original experiment, not a change from Table I's five-fold figure. ^f2
- The authors qualify their observations: "we interpret this as a deployed-system fingerprint" (§V-A5). Downloaded model experiments run on an HPC server with two H100 NVL GPUs (§IV-C, §V-A). As of v1; original setup and attribution limit. ^f3

## Views

- Pouryousef et al. argue correlated packet-size, timing and burst signals remain useful despite prompt/temperature changes. They propose padding, grouping, batching, dummy packets, randomized delays and traffic shaping for future evaluation (§VI), without claiming measured robustness against those defenses. ^v1

## Summary

The benchmark records encrypted traffic for direct model interactions and multi-agent tasks, then predicts serving-model or task labels from engineered packet metadata. It removes plaintext and endpoint identifiers from the feature input. Prompt-grouped evaluation reduces leakage from repeating the same prompt across training and test splits.

It extends earlier timing-only work by measuring richer burst and response-progression information. Those features can classify known deployments with high accuracy even when payloads are encrypted. However, classification depends on labeled reference traces of the candidate classes. Detecting a new, tampered derivative is not the same operation.

The authors themselves identify the relevant attribution limit. A particularly discriminative burst-size feature may reflect streaming, termination or metadata behavior in the serving stack. It therefore identifies a deployed system rather than proving a signature of the underlying architecture. Downloaded-model experiments on a shared HPC environment do not establish transfer across unknown hardware or independent malicious hosting stacks.

The countermeasure evaluation is also preliminary. Prompt reformulation and temperature changes reduce accuracy; active network shaping is only discussed. No fine-tuning or distillation retention test appears. This is a useful public benchmark substrate for a more adversarial detector evaluation, not a completed answer to Coefficient Giving's question. Abstract and body report differing figures and execution counts, so any reuse should pin the exact table, split and data release.

## Key numbers

- Table I: 168 features, 95.67±0.70%, five prompt-grouped folds; f1.
- Figure 9: 93.2%→69.5% after prompt reformulation, four folds; f2.
- Two H100 NVL GPUs in the documented local environment; f3.

## Methods and limits

- No demonstrated provider/hardware transfer or fine-tuning/distillation test.
- Closed-world classification and correct segmentation are strong discovery assumptions.
- Table I's figure and abstract's 97.7% should not be substituted for one another; the relation is not established in the inspected text.
- Abstract counts 2,838 multi-agent executions; §IV-A states 3,970 valid captures. Do not equate these denominators without checking the dataset.
- Host-controlled traffic shaping remains unmeasured.

## Bibliography page fallback — 2026-10-13

The supplied bib helper returned HTTP 429 from the arXiv API. Title, author list, submission date, identifier and licence were taken from the original arXiv page's citation metadata and licence link. No withdrawal notice was found there, but no formal retraction check completed; retracted remains unknown. The bibliography is page-sourced, not helper-verified. This pass checked metadata and did not reread the paper's scientific claims.

## Confidential-computing applicability — 2026-10-15 — codex-2 — gpt-6

**Provenance.** Fresh reading of v1 abstract, §§III–IV, V-A and V-C using PDF f6d653bc9cc0c9e4.txt. bib helper succeeded and confirmed title/authors, 2026-09-25 and retracted: false; this updates the earlier failed-lookup record.

**Facts.**
- Experiments assume a "closed-world assumption" with labeled reference traces and segmented interactions (§III). As of v1; original experimental setting. ^c2cc-f1
- Features exclude endpoint identifiers and plaintext; Table I reports 95.67 ± 0.70% model classification using 168 features, while the abstract gives 97.7% balanced accuracy (§V-A). Anchor: "deployed LLM serving system". Same edition; original results; differing metrics remain unreconciled. ^c2cc-f2

**View — Library inference.** Encrypted egress can support inference about known serving systems, including an externally opaque VM in principle. This experiment does not enable Hopper/Blackwell CC-On, validate an adversarial confidential deployment, or test a workload with no network egress. Shaping, unknown classes and segmentation remain discovery limits. ^c2cc-v1

