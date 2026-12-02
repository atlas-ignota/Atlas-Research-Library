---
type: "source"
kind: "report"
title: "Anthropic's coordinated vulnerability disclosure dashboard"
author: ["Anthropic"]
publisher: "Anthropic"
link: "https://red.anthropic.com/2026/cvd/"
accessed: "2026-11-04"
tier: 2
areas: ["Cyber and infrastructure resilience","AI security and control"]
topics: ["AI vulnerability discovery, maintainer triage and deployed fixes"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Anthropic's coordinated vulnerability disclosure dashboard

**Provenance.** Imported from dot escher 2026-11-04/Anthropic CVD Dashboard - Findings Are Not Installed Fixes.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://red.anthropic.com/2026/cvd/). November 2 is the dashboard snapshot/update date, not a verified first-publication date.

**Who is behind it.** The named publisher supplies the account; its operational or product claims are attributed to that publisher. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "To our knowledge, 629 of these have been patched." (Overview, opening summary). The preceding sentence reports 5,087 disclosed vulnerabilities across 680 projects as of November 2. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f1
- The source states "this does not guarantee that those patches have been widely installed" (Overview, process definitions). Released upstream patches are distinct from widespread installation. Flowchart labels also state 6,009 confirmed of 6,376 firm-reviewed findings. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: The snapshot is useful for following discovery and remediation stages, but supplies no measured patch uptake, exploitation prevented or independent verification of each finding. ^v1

## Summary

Anthropic's dashboard reports its coordinated vulnerability disclosure process and a November 2 snapshot. It states that 5,087 vulnerabilities across 680 projects were disclosed and 629 were known patched upstream. The process distinguishes findings reviewed by external firms, direct disclosures, maintainer acknowledgments, released fixes and advisory identifiers. Released upstream patches do not establish widespread installation. Counts are program statistics published by the organization developing and deploying the tested models, rather than an independent audit. The snapshot is useful for following discovery and remediation stages, but supplies no measured patch uptake, exploitation prevented or independent verification of each finding.

## Methods and limits

Sampled source-fidelity check; no artifact execution or independent replication.

**Import corrections.** November 2 is a snapshot update, not an established original issue date.
