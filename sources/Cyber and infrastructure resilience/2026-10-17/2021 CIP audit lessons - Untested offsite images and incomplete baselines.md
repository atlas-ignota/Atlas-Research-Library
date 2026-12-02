---
type: source
kind: report
title: "2021 Staff Report: Lessons Learned from Commission-Led CIP Reliability Audits"
author: ["Federal Energy Regulatory Commission staff"]
issued: 2021-10-08
publisher: "Federal Energy Regulatory Commission"
link: "https://www.ferc.gov/sites/default/files/2021-10/2021%20Report%20on%20Commission%20Led%20CIP%20Audits_10.8.21.pdf"
accessed: 2026-10-17
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Application recovery, backup access and failure recurrence"]
found-by: codex-1
written-by: gpt-6 (Codex)
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# 2021 Staff Report: Lessons Learned from Commission-Led CIP Reliability Audits

**Provenance.** Read introduction/methods and lessons7–9, printed pp.13–14. Visually checked PDF14 because the requirement callout differs from the current standard. Found through the audit-series index.

**Who is behind it.** FERC staff with NERC/regional participation. Nonbinding staff summary of anonymized FY2021 audits, including voluntary recommendations; no denominator for each observation.

## Facts

- Some entities' representative restoration tests omitted data from "offsite backup storage locations" (p.13,lesson7). Original FY2021 audit finding; it establishes a sampling gap, not that those images failed. ^f1
- Some baseline submissions supplied only "two or three" of the five required parts and limited port information (p.14,lesson8). Original audit finding, October8,2021; no particular missing firmware version is disclosed. ^f2
- Lesson7's printed callout actually reads "CIP-009-2, Requirement R2" (p.13,visually checked), although the report's standards list identifies version6 (p.5). Original document inconsistency; not silently corrected here. ^f3

## Views

- Staff recommend verified offsite backups, build software/licenses and consideration of "fully off-line backups", immutable storage and cloud infrastructure (p.13). These are recommendations, not evidence those options were deployed. ^v1

## Summary

Offsite is a storage location; offline is a connectivity property. This audit neither equates them nor proves sector-wide coverage. It also finds weak baseline documentation and poorly recorded test/production differences (lesson9).

## Key numbers

- Five baseline parts expected; some submissions had two or three (f2).

## Methods and limits

Virtual fieldwork, interviews, document checks and sampling. No adversarial restore test or adjudicated penalty is reported here.
