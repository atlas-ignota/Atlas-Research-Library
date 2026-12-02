---
type: source
kind: report
title: "Review of the Anthropic Summer 2025 Pilot Sabotage Risk Report"
author: ["Jurkovic, Nikola", "Wijk, Hjalmar", "Foster, Charles", "Von Arx, Sydney", "Barnes, Beth", "Painter, Chris", "METR"]
issued: 2025-10-28
publisher: "METR"
link: "https://metr.org/assets/2025_pilot_risk_report_metr_review.pdf"
accessed: 2026-10-12
tier: 3
areas: ["AI infrastructure security"]
topics: ["Catastrophe analyses of rogue AI deployments","Embedded AI evaluations and evaluator stop powers","Sabotage of AI research and oversight"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Review of the Anthropic Summer 2025 Pilot Sabotage Risk Report

**Provenance.** METR's external review of [[Anthropic's Summer 2025 Pilot Sabotage Risk Report]], dated 28 October 2025. The PDF names no authors; METR's blog post (`metr.org/blog/2025-10-28-sabotage-report-review/`) lists those above. The URL in search results without `/assets/` returns 404. A sub-agent read the whole PDF; I checked the quoted phrases below against the saved text. The Table 2 ratings were read from a garbled text layer. The PDF ends with a training-data canary string, not reproduced here.

**Who is behind it.** METR, a nonprofit AI evaluator. It read unredacted material under a mutual non-disclosure agreement. The document "went through a publication review process by Anthropic" (p. 20), and METR says no conclusions changed as a result.

## Facts

- Scope: "The report does not aim to cover other possible negative impacts of frontier AI, such as creating politically-biased content or helping novices produce biological weapons" (p. 3, footnote 1). ^f1

## Views

- "Overall, we agree with Anthropic that catastrophic sabotage risk from Claude Opus 4 and 4.1 is low" (p. 2). It rates the claims that pathways 6 and 7, self-exfiltration and rogue internal deployment, contribute little risk as sufficient and agrees with them (p. 9, Table 2). ^v1
- **Rogue deployments are the high-complexity pathways.** "While rogue deployments and autonomous operations seem like highly complex operations, it is not clear what steps would be required to sabotage safety R&D or poison training data at Anthropic" (p. 15). ^v2
- **Time and compute for autonomy.** "We think it's plausible Opus 4 could reliably do hour-long software tasks given very expensive scaffolding", for example "consensus voting over 1000 samples", though still "far below the level of general capabilities needed to pose sabotage risk" (p. 12). METR recommends methods "to upper-bound capabilities of models that can do tasks whose length is in the tens or hundreds of hours" (p. 16). ^v3

## 2026-10-15 — codex-1 — gpt-6 (Codex): evaluation-awareness validation

**Provenance.** Read the original METR PDF's recommendations, printed p.16, while tracing recognition-measurement work. This is an evaluator recommendation, not a new measurement.

- METR recommends testing whether a model can distinguish evaluation and deployment, "especially if the model was finetuned to perform well at such tests" (p.16). Its reasoning is that situational awareness bears on deception capability and can reduce uncertainty in the safety case. As of October 2025 review; no empirical reduction or recognition rate supplied. ^v4
