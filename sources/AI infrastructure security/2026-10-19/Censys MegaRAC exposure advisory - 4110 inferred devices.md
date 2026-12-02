---
type: source
kind: post
title: "July 2 Advisory: CISA Warning Issued for AMI MegaRAC SPx [CVE-2024-54085]"
author: ["Censys"]
issued: 2025-07-02
publisher: "Censys"
link: "https://censys.com/advisory/cve-2024-54085"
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

# July 2 Advisory: CISA Warning Issued for AMI MegaRAC SPx [CVE-2024-54085]

**Provenance.** Original scanner-company advisory, found by following the exposure branch. Read its own Censys Perspective and metadata. JSON-LD dates publication July 2, 2025 and modification February 18, 2026; the precise observation day is not stated.

**Who is behind it.** Censys sells internet-asset visibility and supplies its own observed-device estimate. Its vulnerability and exploitation descriptions repeat AMI, Eclypsium and CISA, whose primary records were also read.

## Facts

- Censys reports "4,110 exposed devices" (Censys Perspective). As of the unspecified time of writing in a July 2, 2025 advisory, metadata modified February 18, 2026; exact scan day unavailable. Original inferred MegaRAC population, not confirmed-vulnerable or compromised systems. ^f1

- Identification used "TLS certificates believed to be issued by AMI" (same section). As of that observation; original fingerprint method, with an explicit uncertainty about the inferred firmware family. ^f2

- The author says "we cannot reliably infer firmware version" (same section). As of that observation; original limitation, precluding a count of systems below the fixed-version boundary. ^f3

## Views

- Censys recommends treating exposed Redfish instances as potentially vulnerable and checking them. This precaution does not transform its family-level count into verified CVE prevalence. ^v1

## Summary

The advisory contributes a reproducible search approach and an exposure estimate, rather than a new incident report. Certificate-based family identification and missing firmware versions limit interpretation. Its disclosure and KEV dates repeat primary records. The figure should not be compared directly with Eclypsium's roughly 1,000 Shodan instances as a measured growth series: method, coverage and exact observation dates are not aligned.

## Key numbers

- 4,110 inferred exposed devices; exact scan day unstated (Censys Perspective). Publication and metadata modification dates are document dates, not substituted scan dates.

## Methods and limits

No exact scan timestamp, raw cohort, independent exploitation verification or count of vulnerable devices. Firmware-family inference may overinclude or miss OEM customizations.
