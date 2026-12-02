---
type: "source"
kind: "paper"
title: "Evaluating AI Providers' Frontier Safety Frameworks"
author: ["Stelling, Lily","Murray, Malcolm","Galizzi, Bruno","Schaffelder, Max","Campos, Siméon","Papadatos, Henry"]
issued: "2025-12-01"
publisher: "arXiv"
link: "https://arxiv.org/abs/2512.01166"
arxiv: "2512.01166"
doi: "10.48550/arXiv.2512.01166"
license: "CC BY 4.0"
tier: 1
bib: "verified"
accessed: "2026-10-17"
areas: ["AI security and control"]
topics: ["Frontier AI safety ratings and evidence limits"]
found-by: "codex-1"
written-by: "gpt-6.1-sol"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Evaluating AI Providers' Frontier Safety Frameworks

**Provenance.** Read main methods/results/limitations of [arXiv v5, April 30, 2026](https://arxiv.org/pdf/2512.01166); checked substantive 231-page document and appendices. Helper metadata describes initial December 1, 2025 posting; this note pins the read revision. CC BY 4.0 confirmed through arXiv’s license link.

**Who is behind it.** SaferAI authors evaluating public risk-management commitments against their own rubric. Section 4.1 footnote 8 discloses that SaferAI helped write G42’s framework, creating a relevant advisory relationship. Scores are internally peer-reviewed, rather than independently audited.

## Facts

- Twelve frameworks, 65 weighted criteria, four dimensions: risk identification, analysis/evaluation, treatment and governance (§§4.1–4.4). "We assess only Frameworks" (§4.2, p.10), excluding research/model cards; this differs from the first assessment. Original methodology, v5 April 2026. ^f1
- One researcher initially scored three dimensions and another governance; two additional researchers reviewed all scores (§4.5, p.12). "All scores are peerreviewed among the authors." (§3.5, p.10). No external inter-rater reliability statistic is supplied in these sections. Original process report. ^f2
- Frozen results range from 8% to 34%; median 18%, peer-practice ceiling 54%. Anthropic 34%, OpenAI 33%, G42 24%, Meta 21%, DeepMind 20% (§6.1, pp.13–14). The heading "We Assess Presence of Commitments, Not Quality" (§5.2, p.13) limits what these numbers measure. Original assessment. ^f3

## Views

- Authors explain Meta’s ranking above DeepMind, reversing FLI/AI Lab Watch, through narrower framework scope: Meta makes clearer risk-modeling/monitoring commitments, while DeepMind uses more discretionary language (§6.1, p.14). This is a documented scope-driven disagreement, not evidence one scheme is more predictive. ^v1
- SaferAI argues more explicit commitments could improve accountability. Its safety-benefit claim is conditional on framework quality correlating with risk reduction (§6.1), not established by a score-to-event study. ^v2

## Summary

The paper documents the rationale behind a framework-focused rating system and makes extensive scoring justifications available in its appendices. Its four dimensions adapt principles from mature high-risk industries to AI. It deliberately uses an aspirational benchmark, so percentages do not denote the probability of safety or the fraction of accidents prevented. A hypothetical provider adopting the highest-scoring provision for each criterion would score 54% in this snapshot. That calculation describes documented provisions, rather than tested effectiveness.

## Key numbers

The April snapshot’s 34% leader, 18% median and 54% ceiling must not be mixed with the July live tracker’s 35% leader and 59% ceiling.

## Methods and limits

Sections 5.1–5.3 explicitly distinguish documented commitments from actual implementation, and process presence from process quality. Internal practices may be better than disclosures; detailed promises may go unfulfilled. Thresholds can be badly calibrated and auditors ineffective while earning criterion credit. Subjective checklist interpretation remains despite peer review. No empirical future-incident calibration is established in the read methods/results.

