---
type: "source"
kind: "paper"
title: "Decision-based iterative fragile watermarking for model integrity verification"
author:
  - "Yin, Zhaoxia"
  - "Yin, Heng"
  - "Su, Hang"
  - "Zhang, Xinpeng"
  - "Gao, Zhenzhe"
issued: "2023-05-13"
publisher: "arXiv"
arxiv: "2305.09684"
link: "http://arxiv.org/abs/2305.09684"
license: "arXiv perpetual non-exclusive license"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI infrastructure security"
topics: ["Query-based model integrity and tamper detection"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
original: "https://arxiv.org/html/2305.09684"
written-by: "gpt-6"
---

# Decision-based iterative fragile watermarking for model integrity verification

## Provenance
Imported dot draft dot escher 2026-11-05\Decision-based Fragile Watermarking - Sensitivity and Access Limits.md; independently sampled original source as described: Byline/licence, §§3.2/3.3, §4.3 and Tables7/11. Original HTML Table11 cells inspected, preserving headers and rows. Retrieval: https://arxiv.org/html/2305.09684.

## Who is behind it
Academic researchers at East China Normal University, Anhui University, Tsinghua and Fudan as shown in byline. Original method evaluation.

## Facts
- Initial fine-tuning comparisons use 100 samples per method, SGD learning rate 0.001 and 100 rounds; later ordinary-sample comparisons use 10,000 test images. Exact excerpt: "100 samples" (§4.3 Integrity Attack via Weight Modification). As of 2023-05-13. Original source findings/account. ^f1
- For TinyImageNet parameter noise with standard deviation 0.0001, average changed-label fraction is 22% for the proposed method versus 5% for ICIP-2022. Exact excerpt: "average ChangeRate" (§4.3, Table11). As of 2023-05-13. Original source findings/account. ^f2
- Integrity verification rejects when any trigger-set sample changes its predicted label. Exact excerpt: "one of the samples" (§3.3 Integrity Verification). As of 2023-05-13. Original source findings/account. ^f3

## Views
- Yin and colleagues: The authors interpret larger changed-label fractions as higher sensitivity to model modification; adaptive integrity assurance remains untested in these experiments. (§4.3). ^v1

## Summary
The paper proposes fragile input samples intended to reveal small changes to a deployed classifier: the verifier compares current predictions with labels recorded from the original model and rejects integrity if any selected prediction changes (§3.3). Its iterative construction seeks inputs close to decision boundaries, making them more sensitive than ordinary test samples. Fine-tuning experiments initially compare one hundred samples from each baseline over one hundred SGD rounds; later comparisons use the entire ten-thousand-image test set as the ordinary-sample baseline (§4.3). Under parameter noise with standard deviation 0.0001 on TinyImageNet, the proposed samples have a reported average changed-label fraction of 22%, against 5% for ICIP-2022 (Table 11, HTML cell alignment checked). These fractions are not attack-level detection probabilities or false-positive rates. The tested perturbations are ordinary fine-tuning and random noise, not an adaptive backdoor evasion campaign. Generation also includes an input gradient despite the stated black-box framing, leaving access assumptions in need of clarification.

## Key numbers
- Initial fine-tuning comparisons use 100 samples per method, SGD learning rate 0.001 and 100 rounds; later ordinary-sample comparisons use 10,000 test images. (§4.3 Integrity Attack via Weight Modification).
- For TinyImageNet parameter noise with standard deviation 0.0001, average changed-label fraction is 22% for the proposed method versus 5% for ICIP-2022. (§4.3, Table 11).

## Methods and limits
- Byline/licence, §§3.2/3.3, §4.3 and Tables7/11. Original HTML Table11 cells inspected, preserving headers and rows.
- Experiments and implementation were not independently reproduced.
- Selected quotations were checked against the original source in this import. This is source verification, not independent replication or a current deployment audit.

## 2026-11-05 — codex-1 fulltext — gpt-6

**Provenance.** Archived the complete open preprint HTML edition described in Decision-based Fragile Watermarking - Sensitivity and Access Limits - Full text. arXiv:2305.09684v1, 13 May 2023. The launch cache was an abstract page; this conversion uses the complete HTML paper. The HTML conversion includes the paper, acknowledgements, contribution/conflict statements, and references. Platform navigation and reporting forms are omitted. Errant editor/style/orcid conversion fragments outside the paper are omitted. No new experimental finding is asserted by this conversion. ^ft-c1-20261105-decision
