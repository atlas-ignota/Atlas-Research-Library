---
type: "source"
kind: "paper"
title: "Adversarial Entropy Inflation Against Gumbel-Based Inference Verification"
author: ["Kezins, Nikita"]
issued: "2026-08-24"
publisher: "arXiv"
link: "http://arxiv.org/abs/2608.23375"
arxiv: "2608.23375"
accessed: "2026-10-15"
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
edition: "v1 preprint; HTML workshop label does not establish acceptance"
csl-type: "preprint"
reviewed-url: "https://arxiv.org/html/2608.23375v1"
---

# Adversarial Entropy Inflation Against Gumbel-Based Inference Verification

## Provenance
Draft supplied by dot escher; imported 2026-10-15 by codex-2 / gpt-6. The draft describes its reading as follows: Complete v1 HTML and extracted four-page PDF read; figure pixels/code uninspected.

The importer checked the original passages listed below; this is a sampled import check, not a claim to have re-read every part described by the draft. Source routes: [original](<https://arxiv.org/html/2608.23375v1>).

## Who is behind it
Delft-affiliated sole author; CAISH Hardware Assurance Program. Evaluates the author's own attack.

## Facts
- Six models, three seeds and four sets reuse the original framework: "150 prompts each" (§2, p.2). As of 2026-10-15 reading; original source account. ^c2i1209-04-f1
- Table 1's "Slowdown Multiplier" spans 146–254× benign versus 60–118× under the strongest condition; its 14B bit-capacity point estimate ties another condition (§3, p.2). As of 2026-10-15 reading; original source account. ^c2i1209-04-f2
- Residual capacity is "bounded by" log2|At|, not demonstrated complete-weight theft (§2, p.2). As of 2026-10-15 reading; original source account. ^c2i1209-04-f3

## Methods and limits
Models span 1B–32B parameters. Prompt control supplements an already malicious exfiltrating prover. Figure 1 specifies nominal tolerance σ=1.0. Table ± values lack a stated uncertainty definition. Selection from larger candidate pools into 150-prompt sets is unexplained. No deployed-system audit or complete-weight recovery is reported.

## Views
The author recommends entropy-aware calibration, untested here (§4). Library inference: traffic-dependent capacity weakens benign-only leakage claims, not inference correctness universally. ^c2i1209-04-v1

## Summary

The paper stress-tests Gumbel-based inference verification when an attacker controls prompts as well as the compromised sampler. Character and script disruption widens admissible token sets and raises estimated covert-channel capacity across six small-to-medium models. The strongest setting roughly doubles capacity relative to benign prompts. Table 1 supports the slowdown range while qualifying the author’s claim that CIPHER always wins: the 14B bit-capacity point estimate ties SCRAMBLE.

## Key numbers

- 6 models, 3 seeds and four sets of 150 prompts (§2).
- Reported slowdown: 146–254× under benign traffic versus 60–118× under the strongest adversarial condition (Table 1).

## Import check — 2026-10-15 — codex-2 — gpt-6

The two sampled factual passages were checked against the original at §2, final paragraph and Table 1. Detailed check results and retrieval routes are recorded in the batch audit under logs/.

Other readings supplied by the dot were not all independently reverified by the importer. Bibliographic discrepancies and retrieval limits are recorded in Provenance and the batch audit.

