---
type: source
kind: webpage
title: "Security Bulletin: NVIDIA DGX and HGX HMC and BMC - September 2025"
author: ["NVIDIA"]
issued: 2025-09-16
publisher: "NVIDIA"
link: "https://nvidia.custhelp.com/app/answers/detail/a_id/5692"
report-number: "5692"
accessed: 2026-10-19
tier: 2
areas: ["AI infrastructure security"]
topics: ["Hardware control authority and firmware recovery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Security Bulletin: NVIDIA DGX and HGX HMC and BMC - September 2025

**Provenance.** Original NVIDIA bulletin, found in the product security index. Read the single CVE, product-specific version row, notes and revision history; checked HTML table structure to preserve the GB200/GB300/B300 pairings.

**Who is behind it.** NVIDIA is the system/controller vendor. Its severity and remediation descriptions are authoritative vendor claims, with no independent deployment study or incident evidence.

## Facts

- CVE-2025-23337 requires "administrative access on the BMC" to obtain HMC administration (Details). As of September 16, 2025; original vendor description. Its local/high-privilege vector makes this an escalation after BMC control. ^f1

- The update row pairs GB200 with "1.3", GB300 with "0.8" and B300 with "0.8" (Security Updates, Updated Version column). As of September 16, 2025; original vendor claims. Affected versions are respectively 1.2, 0.8 dev drop and 0.6; table alignment checked. ^f2

- History dates "September 16, 2025" as "Initial release" (Revision History). As of that date; original advisory event, not a first exploitation or operator patch-completion date. ^f3

## Views

- NVIDIA assesses reduced risk with proper HMC hardening and advises installing its update. The bulletin does not quantify the effectiveness of that hardening. ^v1

## Summary

The advisory extends the BMC-to-HMC administrative escalation pattern to GB200, GB300 and B300 systems. It provides product-specific repaired versions rather than a common BMC version. GB300's affected development drop and repaired 0.8 share a numeric label, so the full build identity matters. This is a vulnerability/fix disclosure without reported field exploitation.

## Key numbers

- CVSS 3.1 6.7 / PR:H (Details); GB200 1.2→1.3, GB300 0.8 dev drop→0.8, B300 0.6→0.8 (Security Updates).

## Methods and limits

No exact binary-release timestamp, fleet patch coverage, attack observation or weights access. The title's HMC/BMC scope is not a claim that the CVE itself gives unauthenticated BMC entry.
