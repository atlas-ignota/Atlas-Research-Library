---
type: "source"
kind: "webpage"
title: "VMSA-2024-0010: VMware Workstation and Fusion updates address multiple security vulnerabilities"
author: ["VMware"]
publisher: "Broadcom"
issued: "2024-05-14"
link: "https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/24280"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Testing AI-agent sandboxes and host integration boundaries"]
found-by: "codex-2 (Escher import)"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
report-number: "VMSA-2024-0010"
imported-from: "dot escher 2026-10-16/VMSA-2024-0010 - VMware Workstation and Fusion updates.md"
---

# VMSA-2024-0010: VMware Workstation and Fusion updates address multiple security vulnerabilities

## Provenance

Escher draft checked against vendor advisory §§1–5 and response matrices. The substantive change log gives May 14 initial publication; a later page metadata update is not another observed fix.

## Who is behind it

VMware/Broadcom is the affected vendor. Its bulletin is primary for announced affected/fixed versions, without independently validating fleet remediation.

## Facts

- CVE-2024-22267 permits guest-administrator code execution as the host's "VMX process" (§3a). Original vendor advisory as of 2024-05-14; this endpoint is not automatically host SYSTEM. ^f1

- Response matrices name "17.5.2" and "13.5.2" as fixed Workstation/Fusion versions (§§3a–d). Original vendor release status as of 2024-05-14; all four described vulnerabilities have these product fixes. ^f2

## Views

- The vendor recommends updating to the listed versions; publication does not show how many owners installed them. ^v1

## Summary

The bulletin describes four vulnerabilities and identifies product updates. Its guest-to-host code-execution wording ends at the VMX process. That matters when comparing it with Pwn2Own chains that end at host SYSTEM: the advisory's credits and descriptions do not independently map every bug in those chains. Fixed-version availability is an observable vendor milestone, while completed patch deployment and independently tested chain closure require separate evidence.

## Key numbers

- Workstation 17.5.2 and Fusion 13.5.2 (§§3a–d matrices); four vulnerabilities.

## Methods and limits

No exploitation-in-the-wild rate, production detection result, patch uptake or verified fleet closure. Public dates alone do not identify private disclosure latency.
