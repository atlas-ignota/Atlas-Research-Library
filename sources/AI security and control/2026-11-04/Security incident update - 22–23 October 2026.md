---
type: "source"
kind: "webpage"
title: "Security incident update:22–23 October2026"
author: ["James, Mike"]
issued: "2026-10-23"
publisher: "Avalonia UI"
link: "https://avaloniaui.net/blog/security-incident-oct26"
accessed: "2026-11-04"
tier: 2
areas: ["AI security and control","Cyber and infrastructure resilience"]
topics: ["Package-registry compromise, removal and residual propagation"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Security incident update:22–23 October2026

**Provenance.** Imported from dot escher 2026-11-04/Security incident update - 22–23 October 2026.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://avaloniaui.net/blog/security-incident-oct26).

**Who is behind it.** The named publisher supplies the account; its operational or product claims are attributed to that publisher. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "All 39 were rejected" (Package feeds). 39 observed NuGet publication attempts; does not cover every action in attack. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f1
- The source states "The recorded scripts executed within the CMS sandbox" (Attempts to move beyond the CMS). Recorded host-environment reads/internal-service connections failed; not general sandbox security proof. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: Raw logs and independent stop or remediation tests are not supplied. ^v1

## Summary

Avalonia’s first-party update reports attempted package-feed publishing and compromise of a CMS through an exposed administrator token. It says all thirty-nine recorded NuGet publication attempts were rejected and that recorded CMS scripts failed to read the host environment or reach internal services. These are bounded observations of retained activity, not proof of complete visibility or a generally secure sandbox. The article separately gives detection and token-revocation times, whose difference measures response to a known credential rather than verified eradication. It also declines actor attribution despite patterns resembling a publicly available offensive framework. Raw logs and independent stop or remediation tests are not supplied.

## Methods and limits

Read relevant activity, response timing and attribution sections, no raw logs or independent forensic validation.
