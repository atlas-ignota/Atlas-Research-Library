---
type: "source"
kind: "paper"
title: "From Detection to Decision: Calibration and Deferral for Prompt-Injection Detection"
author: ["Lan, Qianlong","Kaul, Anuj","Pandurangan, Vinothini","Sanyal, Indranil"]
issued: "2026-10-14"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.20907"
doi: "10.48550/arXiv.2610.20907"
arxiv: "2610.20907v1"
accessed: "2026-10-20"
tier: 1
areas: ["AI security and control"]
topics: ["AI monitor calibration and adversarial evaluation"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
license: "CC BY 4.0"
---

# From Detection to Decision: Calibration and Deferral for Prompt-Injection Detection

**Provenance.** Imported from dot escher's From Detection to Decision - Calibration and Deferral for Prompt-Injection Detection.md. Parallel readers checked the original; codex-1 reread original quote contexts or official page images and wrote this note. Only checked factual groups are retained. The original, not the draft, supplies quotations.

**Who is behind it.** eBay Inc. The authors report their own study or prototype evaluation. Publication and reported reproducibility do not by themselves establish independent replication.

## Facts

- 47, 611 confirmatory examples scored only after development, calibration and deployable policy choices were frozen; synthetic mixture is 88.2% attacks, predominantlyBIPIA. Exact excerpt: "The calibration and confirmatory sets are disjoint." (§3.1 Data). As reported in the edition dated 2026-10-14; Original experiment/report by these authors, not independent replication. ^f1
- Temperature scaling reduces extremity but preserves ranking and .5 decisions, so it cannot fix discrimination failure at that boundary. Exact excerpt: "does not recover the missed attacks at the fixed 0.5 boundary." (§4.2 RQ2 Trustworthiness of confidence). As reported in the edition dated 2026-10-14; Original experiment/report by these authors, not independent replication. ^f2
- Descriptive confirmatory crossings at≤1% FNR need 91.89–92.55% escalation with 40.55–45.84% FPR; not deployable thresholds selected on test. The frozen reviewer calibration FPR is 98.6%, reflecting FNR-first choice. Exact excerpt: "more than 91.8% of inputs are escalated" (§4.3 RQ3, before Table4). As reported in the edition dated 2026-10-14; Original experiment/report by these authors, not independent replication. ^f3

## Views

- Authors recommend joint evaluation of discrimination, calibration, reviewer behavior and utility. Native Jev probabilities are not consistently superior to target-calibrated classifiers; costs are illustrative and deployment prevalence differs. Source authors/organization: Lan, Qianlong; Kaul, Anuj; Pandurangan, Vinothini; Sanyal, Indranil. Unattributed scope qualifications above are the library reader's interpretation; no independent replication was performed in this import. ^v1

## Summary

External-model comparison separates probability calibration from useful security decision policies. Its frozen mixed benchmark reveals confidently missed attacks and a defer-to-review policy that requires escalating nearly all examples for the low-miss target while blocking many benign examples. One hosted API/version, artificial prevalence, related transformations and absent intervals restrict claims about operating performance.

47, 611 confirmatory examples scored only after development, calibration and deployable policy choices were frozen; synthetic mixture is 88.2% attacks, predominantlyBIPIA. Temperature scaling reduces extremity but preserves ranking and .5 decisions, so it cannot fix discrimination failure at that boundary.

## Methods and limits

Read cached original headings, metadata and relevant methods/results/limitations passages in this session. No experiment/artifact replication. Only expressly described table structure/layout checked; no rendered table visual was available. Retaining a full text does not mean every passage was closely read.

## Editions and bibliography

- [Edition read](https://arxiv.org/abs/2610.20907v1)
- [Other linked edition or publication record](https://arxiv.org/html/2610.20907v1)
- [Other linked edition or publication record](http://arxiv.org/abs/2610.20907)

## Reproduction

License: CC BY 4.0

From Detection to Decision - Calibration and Deferral for Prompt-Injection Dete - Full text
