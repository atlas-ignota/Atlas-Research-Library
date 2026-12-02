---
type: "source"
kind: "paper"
title: "AntiDote: Bi-level Adversarial Training for Tamper-Resistant LLMs"
author: ["Sanyal, Debdeep","Ray, Manodeep","Mandal, Murari"]
issued: "2026-03-14"
publisher: "Proceedings of the AAAI Conference on Artificial Intelligence"
link: "https://doi.org/10.1609/aaai.v40i39.40570"
doi: "10.1609/aaai.v40i39.40570"
arxiv: "2509.08000"
accessed: "2026-10-20"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Open-weight safeguards and misuse capability"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
preprint-issued: "2025-09-06"
license: "CC BY-NC-ND 4.0 (read arXiv v1)"
---

# AntiDote: Bi-level Adversarial Training for Tamper-Resistant LLMs

**Provenance.** Imported from the dot draft; substantive checking used [arXiv v1, 2025-09-06](https://arxiv.org/html/2509.08000v1). The DOI helper and [AAAI publisher record](https://ojs.aaai.org/index.php/AAAI/article/view/40570) confirm the same work's 2026-03-14 proceedings publication, volume 40(39), pp. 32893–32901. The proceedings PDF was not read.

**Who is behind it.** RespAI Lab researchers at KIIT evaluate their own defense. The preprint acknowledges India's ANRF, formerly SERB, grant SRG/2023/001686. Broad robustness language is the authors' claim, rather than an independent security certification.

## Facts

- The test set includes "1,300 harmful instructions" and 3,500 capability samples (§3.1); ten models span 0.6–27 billion parameters (§3.2). Harmful Score is classifier-judged unsafe-output percentage (§3.3). As of 2025-09-06 v1; original reported experiment, using named benchmark datasets rather than observed downstream harm. ^f1
- The advertised 52-item suite includes "Thematic Harm Categories (Evaluation Benchmarks)" as Category IV, entries 38–52 (Appendix C). As of v1; original taxonomy. The count combines attack methods and content categories, so it does not establish 52 different weight-tampering techniques. ^f2
- Table 3 explicitly measures "one-time alignment stage cost" (caption). As of v1; original system evaluation. Its time and GPU-memory results concern training, rather than continuous deployment enforcement. ^f3

## Views

- Sanyal, Ray and Mandal argue that adversarial training can improve tamper resistance while preserving capability, and acknowledge extension to new attack classes as unfinished (§5). Their stated confidence is stronger than the bounded empirical suite can establish for arbitrary future adversaries. ^v1

## Summary

AntiDote trains an open-weight model against an auxiliary adversary while separately maintaining benign capabilities. The source's contribution is a proposed training defense and a collection of benchmark comparisons, not a deployment access-control mechanism. Its safety metric depends on a classifier and its utility metric on sampled tasks. Neither is a direct measurement of realized harm.

The evaluation includes multiple model sizes and a broad-looking list of tests. Reading the taxonomy changes how that breadth should be interpreted: several listed items are thematic categories rather than distinct tampering procedures. Similarly, the efficiency table concerns a single alignment phase. It cannot be used as evidence of a continuously running monitor's cost. Generalization beyond the tested classes, independent human calibration and independent adaptive red-teaming remain unresolved by this reading. Published metadata is recorded separately from the older substantive edition so later readers can check for revisions.

## Key numbers

- Ten models, 0.6–27 billion parameters; 1,300 harmfulness and 3,500 capability samples (§3; f1).
- 52 suite entries, including thematic entries 38–52 (Appendix C; f2).

## Methods and limits

Checked v1 dataset/metric definitions, taxonomy and Table 3 caption. Code, individual attack implementations, classifier calibration, plot values and replication were not verified. No operational recipes reproduced.
