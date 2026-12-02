---
type: "source"
kind: "webpage"
title: "Software Vulnerability Report — Vulnerabilities in the Fox DataDiode Core software"
author: ["Fox-IT","NCC Group"]
publisher: "NCC Group"
link: "https://www.nccgroup.com/software-vulnerability-report/"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Cross-domain channel assurance and deployment"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Software Vulnerability Report — Vulnerabilities in the Fox DataDiode Core software

**Provenance.** Current vendor disclosure found through CVE records; substantive section read from fetch-source and independently by parallel reader. No page publication date is visible, so issued omitted. Also read original CVE Program records for [CVE-2022-47525](https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2022/47xxx/CVE-2022-47525.json) and [CVE-2022-47526](https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2022/47xxx/CVE-2022-47526.json); both were published 30 May 2023.

**Who is behind it.** Vendor's disclosure of an external NATO audit, with mitigation and reputation interests. NATO's underlying audit was not obtained. CVE records corroborate software effects, not a physical diode reversal.

## Facts

- Vendor says findings affected Core 3.4.3 and earlier, were reported 13 July 2022 and fixed in "version 3.4.4" (Vulnerabilities section). Its date for final fixes is26 August 2022. Original vendor account, accessed 16 October 2026; its accompanying claim of less than a month conflicts with those dates. ^f1
- File-transfer path traversal matters only "if file transfers were enabled" (same section). Original vendor account of 2022 findings; CVE-2022-47526 says arbitrary downstream file writes can yield code execution as that node's user (CNA description), repeating the vendor report. ^f2
- A crafted UDP packet can "crash downstream" (same section); CVE-2022-47525 identifies division by zero in the parser. Original vendor disclosure and derivative CVE account of 2022 findings. ^f3

## Views

- Vendor asserts no confidentiality/integrity compromise of the diode itself and no leakage through these defects (same section). Treat this as the vendor's scoped impact assessment; no independent audit report or operational incident record was read. ^v1

## Summary

These are real published defects in software sold with a diode family: a receiving-side parser can be crashed and file-transfer processing can write outside the intended directory, with code execution described by the CVE record. The direction of effects matters. Malicious permitted input can endanger the downstream machine even if the physical link remains one-way.

The vendor attributes discovery to an external NATO audit and identifies affected/fixed software versions, making this stronger than an anecdote about generic air-gap weaknesses. However, neither disclosure supplies evidence of exploitation in the field or reverse optical data flow. The older EAL7 Security Target explicitly excludes software; it cannot be used as evidence that these precise Core versions/configurations were the certified TOE. Nor does the vendor's reassurance about the optical boundary establish system-wide safety.

The timeline needs care: report 13 July 2022 and completed fixes 26 August 2022 are more than a month apart, despite the prose saying less than a month. The CVE publication date isMay 2023, distinct from discovery and patching. No patch-adoption date, service-restoration measurement or incident denominator is available.

## Key numbers

Affected ≤ 3.4.3; fixed 3.4.4; 13 July/26 August 2022 reported events; 30 May 2023 CVE publication.

## Methods and limits

Vendor account plus CVE records derived from it, one finding cluster rather than independent replications. No exploitation performed or exact deployed certified system verified.
