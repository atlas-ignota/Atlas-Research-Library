---
type: "source"
kind: "paper"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Human insider detection and timely containment","Insider threats and access controls at AI organisations"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "Profiling the Invisible Insider: A UEBA-Based Machine Learning Framework for Low-and-Slow Data Exfiltration Detection"
author: ["Lanuwabang, L.","Suprakash, S."]
issued: "2026-08-10"
publisher: "Applied Sciences"
link: "http://dx.doi.org/10.3390/app16167952"
doi: "10.3390/app16167952"
license: "CC BY 4.0"
---

# Profiling the Invisible Insider: A UEBA-Based Machine Learning Framework for Low-and-Slow Data Exfiltration Detection

## Provenance
A recent peer-reviewed candidate found while checking for actual-labelled organisational evaluations. Root read the fetched article's data/labels, split, confusion matrix and incident/limitations passages. DOI helper matches. Supplement was inspected by the parallel reader; this note's facts rely on the main article. Distinguish author-reported labels from independently verified events.

## Who is behind it
Information-technology researchers at Kalasalingam Academy of Research and Education, India. No specific grant or conflicts declared (p.28). Evaluates their own framework on private enterprise data; companies, real insider/incident count and underlying records are not available for external verification. Lower evidential weight than an independently audited operational cohort.

## Facts
- Real data comprise 30 GB of enterprise proxy/Apache logs over six months. Two analysts compared flagged sessions with incident, disciplinary and DLP records, resolving disagreement with a senior investigator. Authors say "each malicious session was linked to a confirmed reported incident" (§3.1, p.5). Original author-reported protocol, 2026; inclusion also covers behavioural policy violations, not only theft. ^f1
- Splitting was 80/20 and stratified by class; authors state "The real-only hold-out is also incident-enriched and is not a random sample of all enterprise traffic" (§3.2, p.7). Original study, 2026. No employee-, incident- or time-disjoint split is established in the passages read. ^f2
- Real-only test matrix: 73,800 malicious and 286,200 normal sessions; TP 66,494, FN 7,306, FP 7,143, TN 279,057 (Table 12, p.21). Authors identify them as "actual strict Real → Real hold-out counts". Recall 90.10%, precision 90.30%, specificity 97.50% (FPR 2.50%). Original reported evaluation, 2026; session metrics, not insider/person detection. ^f3
- In a reconstructed 17-day exfiltration, an alert threshold was crossed on day five after about 23% of volume: "the first threshold crossing occurred only after five days" (§7, p.25). Original retrospective case account, 2026. No live containment or prevented theft is documented. ^f4
- The authors propose future integration into streaming SIEM and evaluation with "end-to-end latency, alert volume, and analyst triage workload" (Future work, p.27). Dataset is not public (p.28). Original limitations, 2026. ^f5

## Views
- Authors favour interpretable behavioural profiling for cumulative small transfers; they acknowledge delay and false-alarm tradeoffs (§§7–8). Operational precision projections use assumed prevalence and should not be described as measured live alert outcomes. ^v1

## Summary
This is an important exception to an overly broad claim that all evaluations use simulated attacks. It reports forensic labels on real logs and provides a traceable real-only confusion matrix, with separate synthetic/hybrid experiments.

The test prevalence of malicious sessions is 20.5%, far above an assumed rare-threat operational stream. At the stated 90.1% sensitivity and 2.5% false-positive rate, the paper's Table 13 projects only about 3.5% precision if malicious-session prevalence is 0.1%; that is a mathematical projection, not an observed deployment result. The selected threshold and analyst cost therefore matter as much as headline recall.

The paper does not establish how many independent real perpetrators or campaigns generated those sessions, nor that related sessions from the same person/incident are kept apart across training and test. A reconstructed day-five alert also fails to establish a prospective warning followed by timely human action. These limits substantially weaken transfer to a new sophisticated insider at an AI developer.

## Key numbers
- 30 GB real logs, six months (§3.1; f1).
- Real-only 360,000 sessions; 20.5% malicious; recall 90.10%, FPR 2.50%, precision 90.30% (Table 12; f3).
- Projected precision about 3.5% at 0.1% prevalence, fixed operating point (Table 13; mathematical projection).
- Retrospective warning day 5/17 after about 23% transferred (§7; f4).

## Methods and limits
Thirty engineered behavioural features; independently fitted real-only model/preprocessing/calibration; LightGBM with stratified within-training cross-validation. Session split, enriched labels, private data, unspecified independent incident/person count, no verified prospective trial and possible within-person/campaign correlation. These are substantive limits on generalisation, not evidence that the reported counts are fabricated.
