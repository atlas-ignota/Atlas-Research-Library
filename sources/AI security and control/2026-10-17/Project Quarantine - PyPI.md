---
type: "source"
kind: "post"
title: "Project Quarantine"
author: ["Fiedler, Mike"]
issued: "2024-12-30"
publisher: "Python Package Index Blog"
link: "https://blog.pypi.org/posts/2024-12-30-quarantine/"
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
license: "Apache-2.0; pypi/warehouse repository LICENSE"
---
# Project Quarantine

**Provenance.** Official implementation post read through web; helper HTTP 429.

**Who is behind it.** The PyPI administrator who developed the feature; explicitly describes staffing constraints.

## Facts

- Quarantine hides a project from ordinary installation: "Project is not installable (hidden from simple index) while in quarantine" (Implementation; as of 2024-12-30; original reporting). ^f1

- It also blocks owner modification: "Project is not modifiable by the project owner while in quarantine" (Implementation; as of 2024-12-30; original reporting). ^f2

## Views

- Fiedler favors a reversible protective state while humans investigate; automation was future work in this edition. ^v1

## Summary

Quarantine differs from yanking: yanked releases remain installable. Administrators can restore visibility or remove a quarantined project. About 140 projects had been quarantined since August 2024; one was cleared. Credible-report automation and per-release handling were still prospective here. Later PSFminutes establish operational automation and finer release-level controls.

## Key numbers

~140 projects since August; 1 cleared(Usage).

## Methods and limits

First-party feature account; no causal outcome evaluation.
