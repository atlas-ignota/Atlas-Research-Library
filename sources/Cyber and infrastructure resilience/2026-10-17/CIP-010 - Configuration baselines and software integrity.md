---
type: source
kind: standard
title: "CIP-010-4 – Cyber Security — Configuration Change Management and Vulnerability Assessments"
author: ["North American Electric Reliability Corporation"]
issued: 2020-11-05
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/globalassets/standards/reliability-standards/cip/cip-010-4.pdf"
report-number: "CIP-010-4; successor CIP-010-5"
accessed: 2026-10-17
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Application recovery, backup access and failure recurrence"]
found-by: codex-1
written-by: gpt-6 (Codex)
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# CIP-010-4 – Cyber Security — Configuration Change Management and Vulnerability Assessments

**Provenance.** Read applicability and R1–R2, version history and media controls in the official PDF; checked the current [NERC catalogue](https://www.nerc.com/standards/reliability-standards/cip), including its embedded status/date records. Issued is Board adoption, not the enforcement date. Successor version 5 is another version of this work; its substantive changes were not reviewed here.

**Who is behind it.** NERC's federally approved reliability-standard process. Requirements describe obligations, not demonstrated fleet condition or attack recovery.

## Facts

- R1.1 requires a baseline listing OS/version or "firmware where no independent operating system exists", installed commercial/open-source and custom software, network-accessible logical ports, and patches (p.6). Applies to high/medium BCS and associated EACMS/PACS/PCA. Original requirement, read October17,2026. ^f1
- R1.3 requires updating the baseline "within 30 calendar days" after completing a deviation (p.7). Original requirement; not a requirement to make a daily recovery image. ^f2
- R2.1 monitors baseline changes at least once "every 35 calendar days" and documents/investigates unauthorized changes; its column covers high-impact BCS and associated EACMS/PCA (p.10). Original requirement; do not extend its scope to all medium assets. ^f3
- R1.6 requires source identity and software integrity verification before specified baseline changes when a verification method is available from the software source (pp.8–9): "Verify the integrity" (p.8). Original requirement, with the stated availability condition. ^f4
- Catalogue status is mandatory enforcement for version4 from October1,2022; version5 is future enforcement from July1,2028. Exact status label: "Subject to Future Enforcement" (catalogue embedded record). Original dated status snapshot, October17,2026. ^f5

## Views

- NERC frames the standard as preventing/detecting unauthorized changes that could compromise BES reliability (Purpose,p.1); no measured recovery-time claim. ^v1

## Summary

The baseline is a documented configuration inventory with authorization, update, monitoring and software provenance controls. Its enumerated minimum does not specify an offline, bootable image or an archive of every native protection setting. That bounded reading should not be converted into an assertion that relay logic can never count as custom software. CIP-009 separately addresses recoverability. Utility workflows in [[Development and Implementation of Practical Processes for NERC CIP-010 Compliance Evaluation]] show how settings repositories can support these duties while still differing from live readback.

## Key numbers

- 30-day baseline update; 35-day monitoring only for the R2.1 applicable systems (f2–f3).

## Methods and limits

Normative-text reading, not an audit or restoration. No offline storage requirement found in R1–R2. Catalogue status is a dated snapshot.
