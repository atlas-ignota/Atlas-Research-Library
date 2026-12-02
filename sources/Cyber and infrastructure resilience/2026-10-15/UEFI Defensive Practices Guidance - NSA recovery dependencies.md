---
type: source
kind: report
title: "UEFI Defensive Practices Guidance"
author: ["National Security Agency Vulnerability Solutions Office"]
issued: 2017-07-27
publisher: "National Security Agency"
link: "https://www.nsa.gov/portals/75/documents/what-we-do/cybersecurity/professional-resources/ctr-uefi-defensive-practices-guidance.pdf"
report-number: "U/OO/217598-17; PP-18-0809"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Hardware control authority and firmware recovery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# UEFI Defensive Practices Guidance

**Provenance.** Official report, revised October 10, 2018, version 1.2. Read cover/history and TPM/update/recommendation passages (printed pp.15–18). Found through NSA/CISA's BMC guide.

**Who is behind it.** NSA engineering guidance, with vendor/tool references; not an incident or recovery-cost study.

## Facts
- The TPM is "a passive measurement holder" (p.15); the report explains that it alone cannot stop a compromised system booting. As of the 2018 revision; original agency explanation. ^f1
- After firmware changes, sealed encryption can "cause a system to fail to boot" (p.17, "POTENTIAL STUMBLING BLOCKS"). As of the 2018 revision; original operational warning, not measured recovery failure frequency. ^f2

## Views
- NSA calls for vendor reference values: "a hash that validates correctness" (p.18). It recommends signed update mechanisms and testing key/password/PCR interactions before deployment (pp.17–18). No numerical confidence given. ^v1

## Summary
Recovery depends on firmware-compatible update authorization and access to encryption recovery keys; custom Secure Boot keys or configuration passwords can impede updates.

## Key numbers
- No incident repair duration or cost; publication/revision dates are not recovery dates.

## Methods and limits
Selected technical guidance, not a tested eradication procedure. Successful boot after a firmware change and restoration of sealed-key access do not by themselves prove absence of an implant. The historic report includes recommendations that require present-day platform-specific interpretation.
