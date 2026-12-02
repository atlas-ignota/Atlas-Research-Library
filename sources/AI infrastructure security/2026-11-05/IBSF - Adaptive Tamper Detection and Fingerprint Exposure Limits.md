---
type: "source"
kind: "paper"
title: "Intersecting-Boundary-Sensitive Fingerprinting for Tampering Detection of DNN Models"
author:
  - "Bai, Xiaofan"
  - "He, Chaoxiang"
  - "Ma, Xiaojing"
  - "Zhu, Bin Benjamin"
  - "Jin, Hai"
issued: "2024"
publisher: "Proceedings of Machine Learning Research235, ICML2024"
link: "https://proceedings.mlr.press/v235/xiaofan24a.html"
accessed: "2026-11-05"
bib: "page"
retracted: false
tier: 1
areas:
  - "AI infrastructure security"
topics: ["Query-based model integrity and tamper detection"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
read-url: "https://www.microsoft.com/en-us/research/wp-content/uploads/2024/06/ICML2024_Boundary_Intersection_Sensitive_Fingerprinting_for_Tampering_Detection_of_DNN_Models.pdf"
---

# Intersecting-Boundary-Sensitive Fingerprinting for Tampering Detection of DNN Models

## Provenance
Dot draft checked against Microsoft-hosted 12-page author PDF, then official PMLR metadata page. Editorial draft title replaced by actual paper title. PMLR metadata reverses first author's name to Bai Xiaofan/Xiaofan, B.; PDF byline gives Xiaofan Bai, so retain Bai family name as draft. Imported from dot escher 2026-11-05; original-source quotations checked on 2026-11-05.

## Who is behind it
Huazhong University of Science and Technology researchers with Microsoft coauthor Bin Benjamin Zhu. Partial funding NSFC grantU20A20177. Authors evaluate their own fingerprinting method; no independent replication or code inspection.

## Facts
- General detection draws fingerprint subsets, compares top-one labels and repeats 100 times for each of 10 tampered models per attack type:1,000 tests, not 1,000 models. Exact excerpt: "we conduct a total of 1000 tests for each attack type" (§5.3, printed p.6).  As of 2024 paper. Original experimental protocol; counts in prose, no flattened-table inference. ^f1
- Adaptive tests generate an additional 1,000 exposed tamper fingerprints plus a separate validation set; exposed-set detection falls to 0%, whereas validation detection is described as declining approximately 10%. Exact excerpt: "the detection rates for the tamper set gradually decline to 0%" (§5.6, printed p.8).  As of 2024 paper. Original adaptive experiment; text says approximately 10% without specifying percentage-point versus relative meaning. ^f2
- The adaptive-attack plot tests one fingerprint at K2 andK6 for BadNets and degradation attacks. Exact excerpt: "using a single fingerprint sample" (Figure 7 caption, printed p.9).  As of 2024 paper. Original figure caption; exact curve endpoints/point replication denominator not inferred. ^f3

## Views
- Bai and colleagues: Diverse fingerprint sources preserve held-out detection under their adaptive attacks; they characterize adaptive attackers as ineffective against IBSF, despite exposed fingerprints becoming bypassable. (§5.6 printed pp.8-9). ^v1

## Summary
IBSF generates samples near intersections of multiple decision boundaries, aiming to make top-one-label responses sensitive to model tampering. Enrollment needs white-box target access; verification is black-box. Experiments cover image datasets, several model families and different tamper types, comparing against SSF and PublicCheck. The ordinary detection denominator is 1,000 randomized checks over 10 independently tampered models per attack type. In adaptive tests, attackers train to preserve labels on exposed fingerprints and successfully reduce detection there to zero; held-out validation fingerprints remain effective with a described modest decline. The experiment therefore supports a particular sampling/secrecy mechanism, not cryptographic model identity or general hostile-host assurance.

The ordinary protocol repeats 100 random-subset checks on each of ten tampered models, yielding 1,000 checks per attack type (§5.3). That denominator should not become 1,000 distinct compromised models. Adaptive tests add 1,000 exposed fingerprints: their detection falls to zero, while a separate validation set is described as declining approximately 10% (§5.6). The text does not disambiguate relative percent from percentage points. The single-fingerprint curve caption is informative about configuration, but exact curve endpoints and per-point repetition counts were not established. False positives, availability against a hostile host and language-model deployment remain outside these results.

## Key numbers
- General detection draws fingerprint subsets, compares top-one labels and repeats 100 times for each of 10 tampered models per attack type:1,000 tests, not 1,000 models. (§5.3, printed p.6).
- Adaptive tests generate an additional 1,000 exposed tamper fingerprints plus a separate validation set; exposed-set detection falls to 0%, whereas validation detection is described as declining approximately 10%. (§5.6, printed p.8).
- The adaptive-attack plot tests one fingerprint at K2 andK6 for BadNets and degradation attacks. (Figure 7 caption, printed p.9).

## Methods and limits
- CIFAR10, GTSRB, ImageNet classifiers, tested tamper attacks and randomized fingerprint subsets. White-box enrollment/trusted distribution; no frontierLLM deployment or independent reproduction. Exact adaptive curve endpoints and repetition denominator not established. False-positive performance not reported in inspected evaluation.

## Full-text conversion - 2026-11-06, codex-1, gpt-6

Archived IBSF - Adaptive Tamper Detection and Fingerprint Exposure Limits - Full text. Complete 12-page official proceedings paper, references and both appendices. Converter notes explain the font-specific repairs, manually checked equations/table, and preserved printed inconsistencies. This pass converts and checks the text; the existing research claims were not independently replicated. ^ft20261106c1
