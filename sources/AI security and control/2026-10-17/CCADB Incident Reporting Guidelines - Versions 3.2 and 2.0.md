---
type: "source"
kind: "standard"
title: "Incident Reporting Guidelines (CCADB): version 3.2 and archived version 2.0"
author: ["Common CA Database"]
issued: "2026-03-20"
publisher: "Common CA Database by the Linux Foundation"
link: "https://www.ccadb.org/cas/incident-report"
accessed: "2026-10-17"
tier: 1
areas: ["AI security and control"]
topics: ["Certificate transparency, CA failures and trust enforcement"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Incident Reporting Guidelines (CCADB): version 3.2 and archived version 2.0

**Provenance.** Primary reporting framework incorporated by Mozilla's root policy; found by following Mozilla's incident guidance. Read the current HTML and the publisher's Markdown, plus archived v2.0. Other edition: [v2.0, effective 2023-10-17](https://github.com/mozilla/www.ccadb.org/blob/master/incident_archive/ir_version_2_0.md). The present rules must not be projected backward onto 2017–2024 incidents.

**Who is behind it.** CCADB supports participating browser/root-store operators and CAs. This is the governance body prescribing its reporting process, rather than an independent evaluation of its effectiveness. No individual byline or research funding is stated.

## Facts

- Initial disclosure: "Within 72 hours of a CA Owner becoming aware of an incident" the owner must disclose a preliminary/full report or respond to an outsider's report (v3.2, “When are reports expected?”). Awareness starts this clock; original policy text, effective 2026-03-20. ^f1
- Full report: "they MUST be posted within 14 days of the incident’s initial disclosure" (same section). This is a separate trigger from awareness. Original, as of v3.2. ^f2
- Attribution is an explicit field: "Choice of “Self Reported”, “Third Party Reported”, or “Audit”" (“Source of incident disclosure”). Filing authorship alone does not identify discoverer. Original, as of v3.2. ^f3
- A CA "MUST respond within 7 days" to questions, and update within three days of action-item changes; ordinary open-report updates fall due within seven days without a specified next-update date (“When are reports updated?”). Original, as of v3.2. ^f4
- Mandatory template headings include Summary, Impact, Timeline, Related Incidents, Root Cause Analysis, Lessons Learned, Action Items, and Appendix; "Fields that are not applicable MUST still be included and marked ‘N/A’" (“Report Templates”). Original, as of v3.2. ^f5
- Closure requires completed actions and no outstanding questions: "a final call for comments will be made by a Bugzilla moderator" (“How are reports closed?”). Action items include evaluation criteria, due date and status. Original, as of v3.2. ^f6
- Historical v2.0 used "within two weeks of the incident" for the full-report deadline (“Incident Reports”), with an initial report within 72 hours of awareness. Its template lacked the present explicit discoverer field and evaluation-criteria/status columns. Original archived edition, effective 2023-10-17. ^f7

## Views

- CCADB recommends publicly measurable remediation evidence, including CT data, audit statements and public policies (“Evaluation criteria”). This is a prescription for checking fixes, not evidence that every closed incident achieved lasting repair. ^v1

## Summary

The framework makes incident reporting a continuing public exchange, extending beyond disclosure to root-cause explanations, questions, corrective actions and moderated closure. It covers deviations from CA policies, CA/Browser Forum requirements, CCADB rules and applicable root-store policies. Audit findings also require incident reports. Separate reports are required for distinct causes, recurrence after closure and missed revocation deadlines.

The current full template distinguishes start, discovery and end; total affected certificates from those remaining valid; and self-discovery from third-party and audit discovery. Impact must explain whether issuance stopped and provide a heuristic outsiders could use to reconstruct the affected corpus, or explain why one is unavailable. Related incidents extend beyond the reporting CA. Actions must map to causes and include means of evaluating effectiveness. The appendix requires detailed certificate evidence, with different permitted formats below and above 10,000 certificates.

## Key numbers

- V3.2: 72 hours from awareness; 14 days from initial disclosure; seven-day response limit; three-day action-change update limit (Facts f1–f4).
- V2.0: same initial 72-hour window, but full report within two weeks “of the incident” (f7); avoid silently harmonizing the triggers.

## Methods and limits

Normative primary documents, not measured compliance. MUST, SHOULD and illustrative good practice have different force. Report counts are not severity rankings: the guidelines explicitly discourage judging a CA by count alone. No historical census was constructed here.
