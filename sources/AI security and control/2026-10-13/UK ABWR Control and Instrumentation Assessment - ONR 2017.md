---
type: source
kind: report
title: "Step 4 Assessment of Control and Instrumentation for the UK Advanced Boiling Water Reactor"
author: ["Office for Nuclear Regulation"]
issued: 2017
publisher: "Office for Nuclear Regulation"
link: "https://www.onr.org.uk/media/documents/gda/uk-abwr/step4/onr-nr-ar-17-017.pdf"
report-number: "ONR-NR-AR-17-017 Revision 0"
accessed: 2026-10-13
tier: 1
areas: ["AI security and control"]
topics: ["Formal verification effort and specification intent","Engineering assurance cases for AI safety"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# UK ABWR Control and Instrumentation Assessment - ONR 2017

**Provenance.** December 2017 regulator assessment; verification sections read with nuclear reader.

**Who is behind it.** UK regulator assessing Hitachi-GE's generic design with nonpublic applicant evidence.

## Facts

- Reviewer flags the verifier being "not independent from the design" (¶133, pp.33–34). As of assessment; original regulator finding. ^f1
- Formal checks exposed dead logic: "identified by the formal verification" (¶138, pp.34–35). As of assessment; reports developer evidence, underlying platform material not independently read. ^f2

## Views

- ONR requires stronger independence and justification of unused logic's harmlessness; accepts combined partial static/dynamic verification for generic assessment with further site-stage obligations (¶¶128–148). ^v1

## Summary

A proof can reveal defects without settling system safety. Shared requirements mistakes, incomplete proof coverage, tools and assurance independence remain review subjects. ONR concurs that production equivalence checking does not count again as an independent confidence-building measure.

## Key numbers

- AF-UKABWR-CI-010, -012, -013 identify follow-up findings, not failure probabilities.

## Methods and limits

Regulator document/technical assessment; generic design acceptance recommendation is not site construction/operation permission. No causal uptake comparison.
