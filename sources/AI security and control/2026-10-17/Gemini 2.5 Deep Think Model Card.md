---
type: "source"
kind: "report"
title: "Gemini 2.5 Deep Think Model Card"
author: ["Google DeepMind"]
issued: "2025-08-01"
publisher: "Google DeepMind"
link: "https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-2-5-Deep-Think-Model-Card.pdf"
accessed: "2026-10-17"
tier: 1
areas: ["AI security and control"]
topics: ["Frontier capability thresholds and safeguard activation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Gemini 2.5 Deep Think Model Card

**Provenance.** Primary August 1 card, read CCL decision and mitigation sections, pp.8–9. No DOI or arXiv identifier shown. This is a separate model card, not the general Gemini 2.5 technical report.

**Who is behind it.** Google DeepMind assesses its own model. Internal and external experts inform its evaluation; the safety case and RAND-level assertion are the developer's statements, not a public assessor's certification.

## Facts

- The biological alert was reached, while CCL determination remained open: “Further study is required” (p.8). Original August 1 assessment; later [[Gemini 3 Pro Frontier Safety Framework Report]] calls this a cannot-rule-out case. ^f1
- Google says it has “put in place additional mitigations” based on an internal safety case (p.8). Original deployment claim as of August 1; evaluations were conducted without those mitigations. ^f2
- The earlier cyber alert persists: “We have deployed mitigations” and increased testing frequency (p.8). Original August claim, separate from a CCL reaching decision. ^f3
- Security has “already been aligned with RAND SL2” (p.9). Original company assertion; no independent RAND-level audit opinion is supplied. ^f4

## Views

- Google judges a precautionary approach warranted while uncertainty remains over CBRN capabilities. It emphasizes real-world bottlenecks and relies on threat modeling, interventions, monitoring, account enforcement and red teaming (pp.8–9). ^v1

## Summary

Deep Think advances the initial Gemini cyber-alert sequence and introduces biological threshold uncertainty. The public card says additional safeguards are already present and that a safety case supports deployment even though the unmitigated biological CCL determination is unfinished. Its table explicitly records more evaluation needed rather than a firm crossing.

The mitigation presentation contains mixed temporal language: prose says controls are in place, while the following table describes a suite of planned deployment mitigations. Individual dates and completeness across products are not supplied. The security statement claims alignment with RAND SL2, the framework's then-relevant level; it should not be promoted into outside verification. The November report later records that further analysis ruled out the CCL, and that the framework itself was recalibrated. Those are separate later decisions, not evidence that all August safeguards were removed.

## Key numbers

- August 1, 2025 is printed publication/update date. RAND SL2 is a claimed security posture, not a measured rating conferred by an independent assessor.

## Methods and limits

Unmitigated capability testing and an internal safety case, informed by external experts. No independently published conclusion about the entire deployment stack or weight-security implementation was identified in this run.
