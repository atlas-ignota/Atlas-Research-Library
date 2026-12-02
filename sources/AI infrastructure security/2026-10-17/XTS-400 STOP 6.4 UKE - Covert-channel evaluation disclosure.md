---
type: "source"
kind: "report"
title: "Certification Report No. CRP242: XTS-400 STOP Version 6.4(UKE), running on XTS-400 Model 3200UKE"
author: ["CESG, UK IT Security Evaluation and Certification Scheme"]
issued: "2008-03"
publisher: "UK Certification Body"
link: "https://www.commoncriteriaportal.org/nfs/ccpfiles/files/epfiles/crp242.pdf"
report-number: "CRP242, Issue 1.0"
accessed: "2026-10-17"
license: "Crown Copyright 2008; reproduction authorised provided the report is copied in its entirety"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Covert-channel capacity and assurance limits"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Certification Report No. CRP242: XTS-400 STOP Version 6.4(UKE), running on XTS-400 Model 3200UKE

**Provenance.** Official Common Criteria archive PDF, read certification statement, consumer caveats and testing sections. Separate from the library's US STOP 6.1.E report; different evaluated version and scheme.

**Who is behind it.** CESG certification body; evaluator LogicaCMG; BAE Systems sponsored/developed the product. Scheme report of a commercial product evaluation, not independent field exploitation evidence.

## Facts

- Certification is dated 6 March 2008 at "EAL5 augmented by ATE_IND.3, ALC_FLR.3" (p.2). Original certification record. ^f1
- Evaluators searched for channels, "validating and building on" developer analysis (§44, p.15). Original evaluation record, 2008. ^f2
- Known channels are acknowledged, with resource-exhaustion delay and program-import controls advised; operational noise is cited (§20, p.7). Exact anchor: "known covert channels". Original caveat, 2008. No numerical capacities appear in those passages. ^f3

## Views

- CESG treats configuration and operational controls as material to residual-channel risk (p.7). This is not a numeric capacity guarantee. ^v1

## Summary

The report establishes that covert-channel analysis occurred and that known channels remained. It does not publish their rates, measurement procedures or finite-message tolerances. Public certification evidence therefore cannot reconstruct a numerical acceptance decision.

## Key numbers

EAL5 augmentation and certification date; no channel-rate table.

## Methods and limits

Report-level disclosure; underlying analysis not available here.
