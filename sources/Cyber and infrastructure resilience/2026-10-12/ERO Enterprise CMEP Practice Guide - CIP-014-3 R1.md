---
type: source
kind: report
title: "ERO Enterprise CMEP Practice Guide: CIP-014-3 R1"
author: ["North American Electric Reliability Corporation","ERO Enterprise"]
issued: 2022-09-21
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/pa/comp/guidance/CMEPPracticeGuidesDL/CMEP%20Practice%20Guide%20CIP-014-3%20R1.pdf"
report-number: "Version 1.1"
accessed: 2026-10-12
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Critical grid asset selection and restoration targets"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# ERO Enterprise CMEP Practice Guide: CIP-014-3 R1

**Provenance.** Public auditing practice guide located through the 2023 NERC evaluation. Read technical-analysis/model sections and revision history. The extraction title says CIP-014-2, but cover and body identify CIP-014-3 R1. On 2026-10-12 the full-text pass checked f1–f3 and v1 against the PDF (the link now redirects to nerc.com/globalassets/.../cmep-practice-guide-cip-014-3-r1.pdf); quotes and pages match. One discrepancy to note: the cover dates version 1.1 "September 19, 2022", while the Revision History (p. 17) gives 09/21/22; `issued` follows the Revision History. Full text: ERO Enterprise CMEP Practice Guide - CIP-014-3 R1 - Full text.

**Who is behind it.** NERC and regional compliance staff. Guidance for auditors, not a new mandatory requirement or an independent effectiveness trial.

## Facts

- The cover describes publication "solely to provide transparency" (p.1). Original disclosure, version 1.1 dated 2022-09-21. ^f1
- Auditors are advised to have a subject-matter expert "demonstrate the results for a sampled selection" (p.16). Original audit practice, same date; documentation alone is insufficient evidence of model correctness. ^f2
- "120 percent" of a facility rating is an illustrative thermal criterion that must be justified, not a prescribed threshold (p.14). Original example, 2022-09-21. ^f3

## Views

- ERO Enterprise recommends checking interconnection coverage, criteria, base-case validity and stability analyses (pp.8–16); professional audit judgment, without quantified confidence. ^v1

## Summary

This guide makes reviewable technical evidence more concrete: it addresses facility-list construction, model assumptions and supporting analyses rather than accepting an unexplained list of critical sites. It distinguishes auditor guidance from industry implementation examples.

Library inference: a survivability rating should require reproducible assessment evidence and sampled demonstrations. Reviewers should verify both the model and the assumptions that make a site appear dispensable. A paper claim that an operator can redirect power may rely on communication or control that the intervention's threat model removes.

These checks improve confidence in asset selection. They still cannot establish the restoration deadline without a model of the recovery process and observed execution evidence. Transfer the audit discipline, then explicitly add time, resources and trusted-control constraints.

## Key numbers

- Version 1.1 dated 2022-09-21; initial version 2021-11-18 (p.17).
- The guide cites a 120%-rating thermal threshold only as an example requiring justification (p.14), not a universal rule.

## Methods and limits

Risk-based compliance review guidance. No national asset count or validated duration result.
