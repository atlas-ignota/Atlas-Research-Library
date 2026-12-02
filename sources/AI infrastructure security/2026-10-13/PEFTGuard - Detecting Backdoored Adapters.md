---
type: source
kind: paper
title: "PEFTGuard: Detecting Backdoor Attacks Against Parameter-Efficient Fine-Tuning"
author: ["Sun, Zhen", "Cong, Tianshuo", "Liu, Yule", "Lin, Chenhao", "He, Xinlei", "Chen, Rongmao", "Han, Xingshuo", "Huang, Xinyi"]
issued: 2025-05-12
publisher: "2025 IEEE Symposium on Security and Privacy (SP)"
doi: "10.1109/sp61157.2025.00161"
arxiv: "2411.17453"
link: "http://dx.doi.org/10.1109/SP61157.2025.00161"
license: "https://doi.org/10.15223/policy-029"
tier: 2
accessed: 2026-10-13
topics: ["Backdoor scanning and poisoning forensics", "Backdoors, data poisoning and secret loyalties"]
areas: ["AI infrastructure security"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# PEFTGuard: Detecting Backdoor Attacks Against Parameter-Efficient Fine-Tuning

**Provenance.** Primary adapter detector, read with a parallel reader: June 10, 2025 arXiv v2, methods, Tables 1/8 and transfer/adaptive limitations, https://arxiv.org/html/2411.17453v2. Proceedings DOI verified with the helper; preprint and IEEE edition are one work. Helper's open route: https://arxiv.org/pdf/2411.17453.

**Who is behind it.** Researchers affiliated with HKUST Guangzhou, Tsinghua, Xi'an Jiaotong, National University of Defense Technology, Nanyang Technological University and Jinan University. They generate PADBench and evaluate their own classifier. Funding details were not established in this reading.

## Facts

- PADBench contains "13,300" benign and backdoored adapters (Abstract). June 2025; original benchmark. ^f1
- Toxic instruction-following detection reaches "100%" (Abstract; Table 1 has AUC 1.000 for both toxic datasets). June 2025; original supervised benchmark result. ^f2
- LoRA-to-AdaLoRA transfer gives "50.00%" accuracy and AUC 0.000 (Table 8). June 2025; original, separate from within-method training/testing. ^f3

## Views

- Sun and colleagues suggest weight-based screening of shared adapters, but state "any variation in input dimensions requires training a new classifier" (§7). Zero-shot generality is therefore bounded. ^v1

## Summary

The detector converts adapter weight updates into features for a trained convolutional meta-classifier. It can screen the adapter without generating model responses. This is a real candidate weight signature of post-training compromise; the classifier learns from many labeled benign and malicious adapters rather than deriving a universal invariant.

Library assessment (inference): its natural adopter is a repository or organization receiving many compatible adapters. That party can maintain a relevant labeled training population and inspect incoming weights before installation. An incident investigator could also preserve an adapter independently from its base model, reducing ambiguity about which artifact changed.

Transfer performance matters more for that adopter than a headline within-benchmark accuracy. A new adapter method or incompatible tensor layout can change the detector's evidence distribution. The AdaLoRA row shows that excellent performance when a detector is trained for a method does not ensure performance when that method is unseen. It should also allow an adaptive trainer to optimize against the classifier and measure retained capability. Such testing would assess operational screening, while provenance records would still be needed to establish who produced the adapter.

## Key numbers

- PADBench: 13,300 adapters (f1).
- Toxic instruction tasks: accuracy 100%, AUC 1.000 (Table 1; f2).
- Unseen AdaLoRA: accuracy 50%, AUC 0.000 (Table 8; f3).

## Methods and limits

Supervised classifier, compatible weight dimensions and representative labeled adapters required. Adaptive perturbations can evade with varying costs (§6.5).

## Versions

The arXiv v2 edition read is CC BY 4.0. The frontmatter licence is the helper's proceedings policy; these are edition-specific.
