---
type: "source"
kind: "webpage"
title: "SandboxGym, How Well Your Sandboxes and Virtual Machines Really Work | Nebula Security"
author: ["Nebula Security team"]
publisher: "Nebula Security"
link: "https://sandboxgym.io/"
accessed: "2026-11-04"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Agent harness and host-side execution boundaries"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# SandboxGym, How Well Your Sandboxes and Virtual Machines Really Work | Nebula Security

**Provenance.** Imported from dot escher 2026-11-04/SandboxGym - Fixed-Snapshot Isolation Failures and Applicability Limits.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://sandboxgym.io/).

**Who is behind it.** The named publisher supplies the account; its operational or product claims are attributed to that publisher. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "against a fixed open-source snapshot" (Appendix). Auditor-reported reproduction applies fixed product snapshots. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f1
- The source states "Results may not apply to later releases" (Appendix). Also excludes inference to private deployments and differing configurations. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: Independent reproduction, per-finding trial denominators and subsequent fixes remain outside this reading. ^v1

## Summary

Nebula Security's SandboxGym page reports a security examination of open-source sandbox products, using the team's own scanning agent and fixed code snapshots. Its appendix states that every retained finding was reproduced, while explicitly limiting applicability to those snapshots and configurations. Later releases, private deployments and different configurations may not share the reported failures. This is therefore evidence about specified execution paths and audit snapshots, rather than a current vulnerability census or a deployment failure rate. The visible page supplies an update date, not a verified initial publication date. Independent reproduction, per-finding trial denominators and subsequent fixes remain outside this reading.

## Methods and limits

Auditor's 32 retained isolation-failure claims not independently reproduced; repository code and exploit artifacts uninspected.

**Import corrections.** Omit issued: unknown; displayed August15 date is last-updated, not initial publication.
