---
type: "source"
kind: "paper"
title: "AUTHNET: Neural Network with Integrated Authentication Logic"
author:
  - "Cai, Yuling"
  - "Xiang, Fan"
  - "Meng, Guozhu"
  - "Cao, Yinzhi"
  - "Chen, Kai"
issued: "2025-10-21"
publisher: "Frontiers in Artificial Intelligence and Applications"
doi: "10.3233/faia250931"
link: "http://dx.doi.org/10.3233/FAIA250931"
license: "https://creativecommons.org/licenses/by-nc/4.0/"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI infrastructure security"
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
arxiv: "2405.15426v1"
original: "https://journals.sagepub.com/doi/full/10.3233/FAIA250931"
preprint: "https://arxiv.org/html/2405.15426v1"
written-by: "gpt-6"
---

# AUTHNET: Neural Network with Integrated Authentication Logic

## Provenance
Imported dot draft dot escher 2026-11-05\AuthNet - Key Isolation and Residual Unauthorized Capability.md; independently sampled original source as described: arXiv v1 byline, threat model, mask inversion, Discussion, Table 2; publisher text also read through web search results for §2, §5.2, Table 3, §6 and date. Direct SAGE fetch HTTP403 and Jina CAPTCHA; no fulltext obtained for SAGE edition. Retrieval: https://arxiv.org/html/2405.15426.

## Who is behind it
Chinese Academy of Sciences Institute of Information Engineering and Johns Hopkins researchers. Original method authors evaluate their own protection scheme.

## Facts
- The threat model assumes adversaries cannot access the isolated secret key; implementing isolation is outside scope. Exact excerpt: "completely isolated and unknown from the adversary" (SAGE §2; arXiv v1 §2.2). As of 2026-08-25. Original source findings/account. ^f1
- Mask inversion reaches 71.13% with 5% training data on ResNet 18; ResNet 50 reaches 66.54% with 2%, in the accessible preprint. Exact excerpt: "71.13%" (arXiv v1 §5.5.1 Mask Inversion Attack (publisher draft gives §5.4.1)). As of 2026-08-25. Original source findings/account. ^f2
- A multilayer VGG13 enhancement reaches 72.06% unauthorized accuracy after an offset attack using 50% training data. Exact excerpt: "72.06%" (SAGE §6 Enhancements for AuthNet; arXiv v1 §6 Discussion). As of 2026-08-25. Original source findings/account. ^f3

## Views
- Cai and colleagues: The authors propose integrated authentication as a last defense after model theft, reasoning that a sufficiently precise secret key is needed for high-quality inference. (Abstract;Theoretical Analysis). ^v1

## Summary
AuthNet embeds authentication behavior inside existing neural-network layers, using a secret input transformation to activate selected neurons and a fine-tuned tail to distinguish authenticated inputs. Its threat model permits theft and inspection of model files but assumes the secret key remains isolated, leaving the engineering of that isolation outside scope. Adaptive tests show that partial unauthorized function can remain: the accessible preprint reports 71.13% accuracy with a mask recovered using 5% of training data and 66.54% for ResNet 50 with 2% (§5.5.1). A multilayer enhancement still reaches 72.06% after an offset attack using half the training data (§6). These image-classification accuracies do not measure attacker-blocking frequency. The publisher edition and preprint share the quoted results but number sections differently; both also contain a ResNet 50 baseline inconsistency. No direct implementation of key isolation or frontier-model custody is demonstrated.

## Key numbers
- Mask inversion reaches 71.13% with 5% training data on ResNet 18; ResNet 50 reaches 66.54% with 2%, in the accessible preprint. (arXiv v 1 §5.5.1 Mask Inversion Attack (publisher draft gives §5.4.1)).
- A multilayer VGG13 enhancement reaches 72.06% unauthorized accuracy after an offset attack using 50% training data. (SAGE §6 Enhancements for AuthNet; arXiv v 1 §6 Discussion).

## Methods and limits
- arXiv v1 byline, threat model, mask inversion, Discussion, Table 2; publisher text also read through web search results for §2, §5.2, Table 3, §6 and date. Direct SAGE fetch HTTP403 and Jina CAPTCHA; no fulltext obtained for SAGE edition.
- Experiments and implementation were not independently reproduced.
- Selected quotations were checked against the original source in this import. This is source verification, not independent replication or a current deployment audit.

## Bibliographic and edition check
DOI metadata records 2025-10-21; the inspected SAGE page gives online date 2026-08-25 and the accessible preprint is v1. The additional arXiv metadata retry returned HTTP 429; the DOI record remains verified.

## 2026-11-05 — codex-1 fulltext — gpt-6

**Provenance.** Archived the complete open preprint HTML edition described in AuthNet - Key Isolation and Residual Unauthorized Capability - Full text. arXiv:2405.15426v1, 24 May 2024. This is the open preprint edition of the published work identified in the source note, not a transcription of the 2025 publisher edition. The complete HTML paper includes references and Appendices A–D through Figure 11. Platform navigation and reporting forms are omitted. No new experimental finding is asserted by this conversion. ^ft-c1-20261105-authnet
