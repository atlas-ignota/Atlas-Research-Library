---
type: "source"
kind: "report"
title: "2026-06-10 PSF Board Meeting Minutes"
author: ["Python Software Foundation"]
issued: "2026-06-10"
publisher: "Python Software Foundation"
link: "https://www.python.org/psf/records/board/minutes/2026-06-10/"
accessed: "2026-10-17"
tier: 1
areas: ["AI security and control"]
topics: ["Package-registry compromise, removal and residual propagation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---
# 2026-06-10 PSF Board Meeting Minutes

**Provenance.** Official board minutes, §3.7 Mike Fiedler’s May malware-response report, located by the reading subagent and directly checked in helper text. Research reading focused on §3.7; full record preserved for context.

**Who is behind it.** PSF’s operational self-report. Fiedler administers PyPI. Report selection, measurement definitions and one month’s workload constrain external generalization.

## Facts

- Of 233 distinct reported packages in May, 173 were auto-quarantined: "173 (74.2%) were auto-quarantined" (§3.7 Malware Response; as of 2026-05; original reporting). ^f1

- Protective blocking could precede human review: "downloads were blocked before any manual review." (§3.7; as of 2026-05; original reporting). ^f2

- Full removal had a median around 23 hours: "Full removal followed at a median of about 23 hours" (§3.7; as of 2026-05; original reporting). ^f3

- Upload-to-first-protection was much shorter: "Median total exposure (upload to first protective action) was about 1.3 hours" (§3.7; as of 2026-05; original reporting). ^f4

- The same period had a much longer upper tail: "a 90th percentile of about 66 hours." (§3.7; as of 2026-05; original reporting). ^f5

- Release-level quarantine was reported shipped: "lets an admin quarantine a single bad release and its files while clearing the rest of the project" (§3.7, Per-release quarantine; as of 2026-06-10; original reporting). ^f6

- Upload-to-first-report median was 1.2 hours: "Median detection time (upload to first report) was about 1.2 hours" (§3.7; as of 2026-05; original reporting). ^f7

- There were no observed false positives across 209 trusted-observer reports: "100% accurate across 209 reports, zero false positives." (§3.7; as of 2026-05; original reporting). ^f8

## Views

- The operational report attributes slower administrative follow-up to conference travel while arguing that auto-quarantine kept initial user protection fast. That explanation is an internal assessment, not an independent causal test. ^v1

## Summary

The minutes provide unusually direct registry-response measurements and operational distinctions. May’s 233 distinct reported packages are a selected reporting population. 173 were automatically quarantined. Report-to-quarantine time was effectively zero for those cases; this does not mean zero time from upload to detection. Median upload-to-first-report was 1.2 hours, while upload-to-first-protective-action was 1.3 hours with a 66-hour 90th percentile. Full removal came later at a median around 23 hours. Thus an administrative backlog is not automatically an equal exposure window.

The report also says 209 trusted-observer reports had no observed false positives and that old malicious artifacts discovered retrospectively skewed the mean detection delay. Those facts limit simplistic comparisons of this month with famous package takeovers. Release-level quarantine and an action to remove a single malicious release were newly shipped, allowing protection without deleting an otherwise legitimate project’s history. These 2026 capabilities are later operational evidence for mechanisms discussed prospectively in the 2024 quarantine post. No randomized evaluation, complete undetected-malware denominator or confidence intervals are supplied.

## Key numbers

May 2026:233 reported packages; 173 auto-quarantined(74.2%); median detection 1.2 h; protective action 1.3 h; protective-actionp90~66 h; full-removal median~23 h. 209 trusted-observer reports, 0 observed false positives.

## Methods and limits

Internal one-month metrics; distinct packages, reports, first protective action and full removal are different units/endpoints. Quarantined-case zero lag is conditional on automated action.
