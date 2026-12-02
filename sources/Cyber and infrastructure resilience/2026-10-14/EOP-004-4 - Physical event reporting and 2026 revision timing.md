---
type: source
kind: standard
title: "EOP-004-4 — Event Reporting"
author: ["North American Electric Reliability Corporation"]
issued: 2017-02-09
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/globalassets/standards/reliability-standards/eop/eop-004-4.pdf"
report-number: "EOP-004-4"
tier: 1
accessed: 2026-10-15
areas: ["Cyber and infrastructure resilience"]
topics: ["US frontier AI incident-reporting implementation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# EOP-004-4 — Event Reporting

**Provenance.** Original NERC standard. Read R1/R2, Attachment 1, version history and explanatory material; parallel reader also checked [EOP-004-5](https://www.nerc.com/globalassets/standards/reliability-standards/eop/eop-004-5.pdf), [NERC's 2026 regulatory index](https://www.nerc.com/who-we-are/regulatory/ferc-orders-and-rules/2026) and the [March 2026 implementation plan](https://www.nerc.com/globalassets/standards/projects/2023-01/final-documents/2023-01-eop-004-5-implementation-plan_final-version_clean_032726.pdf). Issued is Board adoption; version history records FERC approval January 18, 2018. The later standard and plan are related documents, not duplicate editions of this note's work.

**Who is behind it.** NERC's reliability standard under governmental approval. Original compliance obligations; event categories do not constitute independent incident verification.

## Facts

- R2 requires reporting by the later of 24 hours after recognition of meeting a threshold or the “next business day”, ending 4 p.m. local (p. 1). R1 requires an operating plan identifying recipients. Original requirements, checked October 14, 2026. ^f1
- For TO/TOP/GO/GOP/DP functions, facility damage due to “actual or suspected intentional human action” is reportable (Attachment 1, p. 7). Original threshold, same date; this row has no major-outage prerequisite. ^f2
- The corresponding physical-threat row includes “Suspicious device or activity at its Facility.” (same page). Original threshold, same date; RC/BA/TOP have additional control-center and BES-emergency-related rows. ^f3
- The standard permits use of “DOE-417” instead of NERC's form, but the report must reach recipients specified in the reporting plan (Attachment 1 note, p. 6; instructions p. 10). Original form-substitution provision, same date. ^f4

## Views

- NERC's purpose is enabling analysis of system events; the supplemental rationale allows one report for an organization with multiple registrations (p. 12). No report-completeness or prevention-effectiveness estimate is provided. ^v1

## Summary

EOP-004 reporting and CIP-014 protection have different scopes. This reporting standard applies to registered reliability-coordinator, balancing-authority, transmission-owner/operator, generator-owner/operator and distribution-provider functions. Its physical-event rows include intentional damage and suspicious devices/activity without requiring a cascade or a very large customer interruption.

The operating plan identifies who must receive each report. The standard permits a DOE form substitution, but using that form does not eliminate the recipient obligation. **Library inference:** operators need a combined reporting map for DOE, NERC-plan recipients, law enforcement and state rules. A single submission interface should not be presumed to satisfy every channel.

The 2026 revision requires careful date handling. NERC's index reports FERC approval of EOP-004-5 on August 10, 2026. The implementation plan defers effectiveness until the first calendar quarter after its twelve-month implementation period and retires -4 immediately beforehand. October 1, 2027 is the inferred U.S. effective date if the approval order's effective date is August 10 and contains no different instruction. The official effective-date matrix and full approval order were not recovered here, so this calculation is explicitly provisional. Approval is not immediate replacement.

For threat research, preserve the difference between suspected action and established causation. Reports may be required precisely because the event is uncertain. That makes them useful early-warning evidence, while leaving final attribution, transformer ratings and actual damage outcomes for investigation and follow-up.

## Key numbers

- Later of 24 hours/next business day, 4 p.m. local: R2 (f1).
- EOP-004-5: Board adoption June 17, 2026; FERC approval August 10, 2026, per NERC's regulatory index.
- Twelve-month/first-calendar-quarter implementation formula: implementation plan p. 2. October 1, 2027 is an inference requiring matrix/order verification, not a date directly quoted from this standard.

## Methods and limits

Normative requirements and implementation documents. No incident census. Jurisdiction and entity function matter. A report obligation does not establish a mandate to install drone countermeasures.

## Full-text upkeep — 2026-10-14

Original source retrieved or read through primary web access, but no applicable reproduction grant was verified. Kept wanted; no confidential-document or exhausted-download claim.

Checked route: [https://www.nerc.com/globalassets/standards/reliability-standards/eop/eop-004-4.pdf](https://www.nerc.com/globalassets/standards/reliability-standards/eop/eop-004-4.pdf). The library does not contain a new complete reproduction from this pass.

## Full-text route recheck — codex-1, 2026-10-14

The primary EOP-004-4 PDF downloaded successfully: 14 physical pages, ending at printed page 14 of 14. Title, ending and possible rights notices were inspected. NERC’s current Legal & Privacy Policy and Terms of Use Policy were checked from their embedded `mainBodyHtml`, which the helper’s normal text conversion omits. No applicable reuse grant for a complete library reproduction was established. Keep `full-text: wanted`; download failure and confidentiality are not the blocker. The note’s reporting-rule analysis was not revalidated in this pass.
