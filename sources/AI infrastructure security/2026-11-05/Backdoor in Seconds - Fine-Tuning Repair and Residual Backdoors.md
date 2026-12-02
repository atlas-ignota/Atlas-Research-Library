---
type: "source"
kind: "paper"
title: "Backdoor in Seconds: Unlocking Vulnerabilities in Large Pre-trained Models via Model Editing"
author:
  - "Guo, Dongliang"
  - "Hu, Mengxuan"
  - "Guan, Zihan"
  - "Guo, Junfeng"
  - "Hartvigsen, Thomas"
  - "Li, Sheng"
issued: "2025-11-10"
publisher: "Proceedings of the 34th ACM International Conference on Information and Knowledge Management"
doi: "10.1145/3746252.3761408"
link: "http://dx.doi.org/10.1145/3746252.3761408"
license: "CC BY4.0 on matching arXiv v2"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI infrastructure security"
topics: ["Backdoor removal and behavioral recovery"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
arxiv: "2410.18267v2"
original: "https://pmc.ncbi.nlm.nih.gov/articles/PMC12703712/"
preprint: "https://arxiv.org/html/2410.18267v2"
written-by: "gpt-6"
---

# Backdoor in Seconds: Unlocking Vulnerabilities in Large Pre-trained Models via Model Editing

## Provenance
Imported dot draft dot escher 2026-11-05\Backdoor in Seconds - Fine-Tuning Repair and Residual Backdoors.md; independently sampled original source as described: PMC original article body through Jina, especially Challenges, threat model, Adaptive Defense Method; matching arXiv v2 byline and Table7 because PMC Jina omitted tables. Raw arXiv HTML rows and cells inspected. Retrieval: https://r.jina.ai/https://pmc.ncbi.nlm.nih.gov/articles/PMC12703712/; alternate https://arxiv.org/html/2410.18267.

## Who is behind it
University of Virginia and University of Maryland researchers, verified from arXiv byline. Authors developed the attack; experimental results not independently reproduced.

## Facts
- The attacker can obtain and modify model structure as well as parameters. Exact excerpt: "structure and parameters" (PMC §3.2, Challenges and Desiderata, Attacker Capability; arXiv §2.2). As of 2025-11-10. Original source findings/account. ^f1
- Full-model fine-tuning on ViT/CIFAR-10 yields 0% attack success and 98.40% clean accuracy. Exact excerpt: "Fine-tune the whole model" (arXiv v2 Appendix I, Table7; original PMC §6 Adaptive Defense Method cites Table7). As of 2025-11-10. Original source findings/account. ^f2
- Last-three-layer tuning retains 100% attack success and 97.63% clean accuracy; LoRA retains 100% and 97.70%. Exact excerpt: "tuning only the latter part of the model does not affect our attack" (PMC §6, Adaptive Defense Method; arXiv v2 Appendix I and Table7). As of 2025-11-10. Original source findings/account. ^f3

## Views
- Guo and colleagues: The authors argue full-model tuning can defend this attack but is costly; they expect parameter-efficient tuning to be the practical choice, which leaves the tested attack effective. (Adaptive Defense Method). ^v1

## Summary
The authors introduce EDT, a training-free backdoor method that inserts a lightweight codebook into a pretrained model and substitutes representations when a trigger is recognized. The attacker can modify structure as well as parameters; this is broader than a weight-only compromise. The paper evaluates vision and multimodal models and separately considers downstream clean fine-tuning. Its repair comparison uses a ViT backbone on CIFAR-10. Full-model tuning reports zero attack success with 98.40% clean accuracy, whereas tuning the final three layers or using LoRA retains 100% attack success with clean accuracies of 97.63% and 97.70% (Table 7, checked in the matching arXiv version). Thus normal utility can coexist with the inserted behavior. The authors argue that cheaper parameter-efficient tuning is a practical response, but do not measure defender adoption. The limited repair comparison supplies no universal eradication guarantee or evidence about already distributed copies.

## Key numbers
- Full-model fine-tuning on ViT/CIFAR-10 yields 0% attack success and 98.40% clean accuracy. (arXiv v 2 Appendix I, Table 7; original PMC §6 Adaptive Defense Method cites Table 7).
- Last-three-layer tuning retains 100% attack success and 97.63% clean accuracy; LoRA retains 100% and 97.70%. (PMC §6, Adaptive Defense Method; arXiv v 2 Appendix I and Table 7).

## Methods and limits
- PMC original article body through Jina, especially Challenges, threat model, Adaptive Defense Method; matching arXiv v2 byline and Table7 because PMC Jina omitted tables. Raw arXiv HTML rows and cells inspected.
- Experiments and implementation were not independently reproduced.
- Selected quotations were checked against the original source in this import. This is source verification, not independent replication or a current deployment audit.

## Bibliographic and edition check
Published DOI verified; the additional arXiv metadata retry returned HTTP 429. The matching v2 preprint supplied the inspected Table 7 and its CC BY 4.0 licence.

## 2026-11-05 — codex-1 fulltext — gpt-6

**Provenance.** Archived the complete open preprint HTML edition described in Backdoor in Seconds - Fine-Tuning Repair and Residual Backdoors - Full text. arXiv:2410.18267v2, 25 October 2024. This is the open preprint edition, distinct from the 2025 proceedings record identified by the source note’s DOI. Complete HTML paper, references, and Appendices A–K through K.2. Platform navigation and reporting forms are omitted. The original source note’s findings and edition distinctions are retained. No new experimental finding is asserted by this conversion. ^ft-c1-20261105-backdoor
