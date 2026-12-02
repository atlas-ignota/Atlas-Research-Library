---
type: "source"
kind: "paper"
title: "KBF: Knowledge Boundary as Fingerprint for Language Model and Black-Box API Auditing"
author: ["Fang, Yijia","Feng, Yiqing","Li, Bingyu","Zhou, Mingxun"]
issued: "2026-05-28"
publisher: "arXiv"
link: "https://arxiv.org/abs/2605.29524"
arxiv: "2605.29524"
accessed: "2026-10-16"
license: "CC BY 4.0"
tier: 3
areas: ["AI infrastructure security"]
topics: ["LLM fingerprinting, watermarking and lineage attribution"]
found-by: "dot escher; codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://arxiv.org/html/2605.29524v3"
---

# KBF: Knowledge Boundary as Fingerprint for Language Model and Black-Box API Auditing

## Provenance

Imported from Escher’s October 16 draft; two original factual passages independently checked in this run. Read edition: [original](https://arxiv.org/html/2605.29524v3). Scope: v3 byline/license and registry history; §5.2 main substitution/control counts and Appendix D R8 wrapper stress test. Also read conclusion/interpretation passages cited in Views. Read revision: 2026-09-30.

## Who is behind it

HKUST, Xidian and Beihang authors evaluate their own protocol; funding unverified.

## Facts

- The authors flag all "155 economically relevant substitutions" with no rejection among 16 same-reference trials (§5.2; original v3 results, 2026-09-30). ^f1
- The extended wrapper stress test produces false positives in "2/80 trials", both on GLM-4.7-Flash (Appendix D, R8; original v3 results, 2026-09-30). ^f2

## Views

- Fang et al. interpret flags as statistical screening of reference inconsistency (§5.6); no calibrated confidence stated. ^v1

## Reading limits

Partial-routing, field audits and independence assumptions were not audited; counts are author-reported.
