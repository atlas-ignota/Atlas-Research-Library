---
type: source
kind: post
title: "Evaluating The ICS ATT&CK Evaluations"
author: ["Peterson, Dale"]
issued: 2021-07-27
publisher: "Dale Peterson / Digital Bond"
link: "https://dale-peterson.com/2021/07/27/evaluating-the-ics-attck-evaluations/"
accessed: 2026-10-17
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["ICS intrusion detection evaluation and deployment evidence"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Evaluating The ICS ATT&CK Evaluations

**Provenance.** An ICS practitioner's contemporary first-person review of MITRE's published results and vendor reports. Found through evaluation searches; complete article read via browser and fetch-source. It is an analysis of the evaluation, not a second product experiment.

**Who is behind it.** Peterson writes as an ICS security adviser and publisher at Digital Bond. His perspective emphasizes owner usefulness and competitive comparisons; no funding disclosure accompanies the article. He did not conduct MITRE's measurements.

## Facts
- Peterson reports Claroty was "scored on 50 substeps" while the other participants were scored on 100, because Claroty used network traffic without Windows logs (§ The Reports). As of July 2021; repeats [MITRE's results](https://attackevals.mitre-engenuity.org/ics/triton/), not independently reverified here. ^f1
- He reports "None of the products actively queried the PLC" and that two associated substeps were excluded (§ The Reports). As of July 2021; repeats the evaluation record; historical result host inaccessible this session. ^f2

## Views
- Peterson regards Rockwell/CIP support and the required controller changes/new communications as relatively easy, expected detections. He questions custom attack code where standard engineering software could have achieved the action with fewer distinctive signs (§ The Attack Scenario). This is expert judgment, not a measured evasion comparison. ^v1
- He says avoiding comparative interpretation left too much work to asset owners, and proposes a future scenario withheld from vendors and designed to evade some products (§ Conclusions). He simultaneously calls the existing scenario realistic and professionally executed. ^v2
- His claim that all five products detect the important kill-chain stages is a broad synthesis, not evidence that all 100 substeps generated actionable alerts (§ The Attack Scenario; The Reports). ^v3

## Summary
This review is useful mainly for its critique of what an owner can infer from headline coverage. Different data-source choices change denominators. Network-only and network-plus-Windows-log products cannot be treated as equivalent merely because both show high visibility. The article asks whether a known, well-supported protocol and conspicuous controller modifications are a demanding test of detection.

The argument does not supply a controlled false-positive comparison, actual detection-time distribution or analyst labour measurement. Its reading of MITRE's detailed result pages is secondary evidence here: the old results domain failed to resolve during this run. The source's strongest original contribution is the practitioner's criticism of scenario difficulty and report usability, which should remain attributed as views.

## Key numbers
- Reported scoring denominator: 50 Claroty substeps versus 100 for the other four participants (The Reports; f1). This reader has not reconstructed a cross-vendor table.

## Methods and limits
Unblinded expert review of public material. No new attacks, independent scoring or analyst experiment; assertions about future detection and counterfactual TRITON discovery remain judgments.
