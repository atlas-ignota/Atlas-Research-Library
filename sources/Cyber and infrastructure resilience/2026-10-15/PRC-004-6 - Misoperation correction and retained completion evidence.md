---
type: source
kind: standard
title: "PRC-004-6 — Protection System Misoperation Identification and Correction"
author: ["North American Electric Reliability Corporation"]
issued: 2020
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/globalassets/standards/reliability-standards/prc/prc-004-6.pdf"
report-number: "PRC-004-6"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Protective relay reliability and maintenance"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# PRC-004-6 — Misoperation correction and retained completion evidence

## Provenance

Original NERC standard; read applicability, R1–R6/measures, retention and version history. Found by tracing MIDAS's relationship to reliability standards. Version history records FERC approval September 17, 2020. No DOI/arXiv ID.

## Who is behind it

NERC specifies mandatory analysis and correction. An enforcement requirement is distinct from a measured correction rate. Several functions, including RAS and non-protective/control functions, are excluded.

## Facts

- R1 generally gives the interrupting-device owner "120 calendar days" to identify whether its components caused a misoperation; R2/R3 govern coordination with other owners (pp.2–3). Original requirement, retrieved 2026-10-15. ^f1
- Within 60 days after first identifying a cause, R5 requires a CAP and assessment of applicability elsewhere, or a justified declaration that further correction is outside the owner's control or would not improve reliability. Exact alternative: "no further corrective actions will be taken" (p.3). Original requirement, same date. ^f2
- R6 requires implementing and updating each CAP "until completed"; M6 names work-management, work-order and maintenance evidence (p.4). Original requirement, same date. ^f3
- Completion evidence is retained for "a minimum of 12 calendar months" after CAP completion, with longer retention for unresolved noncompliance (p.5). Original rule, same date. ^f4

## Views

- Library inference: mandatory cause investigation and follow-through are useful, but a declaration of no further action must remain a distinct reporting state from successful repair. ^v1

## Summary

PRC-004 supplies the correction obligation behind misoperation reporting: determine responsibility, investigate cause, assess similar systems and implement corrective actions. It requires evidence of completed actions and revision history. R4 is reserved in this version; the remaining requirements should be cited by their actual numbers.

The separate [[MIDAS Data Reporting Instructions - NERC 2026]] specify the recurring Section 1600 reporting fields. In particular, MIDAS requires corrective-action status but makes descriptions and actual/target completion dates voluntary. Therefore mandatory retained completion evidence does not ensure a complete centrally reported timeline or a public installation count.

## Key numbers

- R1: 120 days; R5: 60 days after first cause identification; completion evidence: minimum 12 months, subject to qualifications (f1–f4).

## Methods and limits

Normative text, not a compliance-outcome study. R6 uses the CAP timetable and revisions; no universal hardware-completion deadline is inferred. Excluded functions and the composite-system definition limit transfer to independent hardwired protection.
