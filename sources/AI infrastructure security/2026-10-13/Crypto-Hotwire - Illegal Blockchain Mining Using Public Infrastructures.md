---
type: source
kind: paper
title: "Crypto-Hotwire: Illegal Blockchain Mining at Zero Cost Using Public Infrastructures"
author: ["Coutinho, Felipe Ribas", "Pires, Victor", "Miceli, Claudio", "Menasche, Daniel Sadoc"]
issued: 2021-01-04
publisher: "arXiv"
link: "http://arxiv.org/abs/2101.00845"
arxiv: "2101.00845"
accessed: 2026-10-13
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Verifying a threat is gone after eviction or eradication"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: preprint
bib-checked: 2026-10-13
---

# Crypto-Hotwire: Illegal Blockchain Mining at Zero Cost Using Public Infrastructures

**Provenance.** UFRJ study of university mining incidents, found by the research-computing reader. Parent read arXiv v1 [HTML](https://arxiv.org/html/2101.00845), particularly §§3–5. The page identifies SOCCA 2020; this preprint is a version of that work. Bibliographic metadata was subsequently verified with the supplied bib helper on 2026-10-13.

**Who is behind it.** Four UFRJ academic authors analyzing their university's security notifications and separate lab mining experiments. No security-product sales claim; operator-local evidence and a small affected population. Funding is not stated in the read text.

## Facts

- Security telemetry contains 144 mining notifications during January–February 2018, with observed mining notifications January 17–February 28 (§4; Figure 1). Quote: “The notifications are daily”. Original university records; repeated notifications do not represent 144 independent intrusions. ^f1
- On January 24, 2018, “the mining problem was solved provisionally, reinstalling some machines in the system” (§4). Original account of attempted remediation. ^f2
- The attack vector remained active and activity resumed January 25 (§4): “the problem returned”. Original recurrence, one calendar day after the reinstall action; no exact hours supplied. ^f3

## Views

- Coutinho and colleagues assess that mining with less network interaction would be harder to detect (§4), reasoning from pool traffic that exposed the observed activity. This counterfactual is not experimentally measured. ^v1

## Summary

The study supplies a useful failure endpoint: an intervention that appeared to resolve unauthorized mining was followed by its return. It identifies the unresolved attack vector as the reason. The exact time from the first security notification to the reinstall action is not published, so the case cannot supply an alert-to-containment latency.

Recurrence is more informative than the date of the first remedial action. A copied or re-created workload can exploit the same authority or access route after its previous process has been removed. A compute-response experiment should therefore record both the first cessation and whether useful unauthorized computation can resume. Restoration of ordinary service and removal of a miner from selected machines are insufficient to establish the latter.

The notification count also illustrates a denominator problem. A daily detector can repeatedly count the same activity on the same hosts. Treating those counts as independent compromises would exaggerate the evidence and yield misleading incident rates. Likewise, the first and last observed notification dates establish an observation span, not uninterrupted runtime of a single program.

The separate lab experiments concern mining economics on ordinary CPUs. They do not establish access to frontier-capable GPUs or the resource needs of a covert model deployment. The operational case remains relevant as a small-scale example of unauthorized use and failed durable removal in shared research infrastructure.

## Key numbers

- §4: 144 daily notifications; observed span January 17–February 28, 2018 (^f1).
- §4: January 24 reinstall; January 25 recurrence (^f2–^f3).
- §5: approximately three affected machines; three CPU configurations in the separate experiment.

## Methods and limits

University ticket and SGIS security notifications, physical audits and lab experiments. Missing notifications during network maintenance; no individual alert/compromise timestamps, response percentiles, continuous-runtime trace or verified final eradication. Physical access is discussed, but every observed episode is not attributed to an insider.
