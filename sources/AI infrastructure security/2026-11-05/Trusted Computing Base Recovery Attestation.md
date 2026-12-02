---
type: "source"
kind: "webpage"
title: "Trusted Computing Base Recovery Attestation"
author:
  - "Intel"
publisher: "Intel"
link: "https://www.intel.com/content/www/us/en/developer/topic-technology/software-security-guidance/trusted-computing-base-recovery-attestation.html"
accessed: "2026-11-05"
tier: 2
areas:
  - "AI infrastructure security"
topics: ["Attestation evidence, appraisal and admission policies"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
status: "unreviewed"
standing: "noncanonical"
retracted: false
---

# Trusted Computing Base Recovery Attestation

## Provenance
Intel operational guidance, found in the 2026-10-22 Escher inbox draft. The current source's introduction and PCS collateral-availability section were checked on 2026-11-05; processor-table rows were not independently verified.

## Who is behind it
Intel manufactures the processors and operates the provisioning services described. This is authoritative vendor documentation of its published API schedule, with a commercial interest in confidential-computing adoption; it is not independent evidence of deployment or enforcement.

## Facts
- Intel's early collateral endpoint returns TCB-R22 collateral "starting August 11, 2026" (Provisioning Certification Service (PCS) Verification Collateral Availability). Original published schedule, as read 2026-11-05. ^f1
- Standard or unspecified requests normally lag early publication by "approximately 12 months" (same section). Original API policy, as read 2026-11-05; the interval is qualified by unless otherwise specified. ^f2
- Standard collateral for TCB-R20 is returned "starting August 12, 2026" (same section). Original schedule, as read 2026-11-05. ^f3
- Intel schedules standard TCB-R21 collateral "starting February 10, 2027" (same section). Original schedule, as read 2026-11-05; future execution has not been observed. ^f4

## Views
- Intel says all relevant parties must deploy recovery updates so relying parties can compare platform reports with signed references and decide what to trust (introduction). The source assigns a verification role to the relying party; it does not demonstrate that every relying party rejects obsolete states. ^v1

## Summary
Intel documents how attestation collateral changes during trusted-computing-base recovery for SGX and TDX. Its PCS API can return early or standard collateral, and leaving the selection undefined uses the standard schedule. The stated interval between early and standard publication is approximately twelve months unless otherwise specified. The page's concrete schedule places TCB-R22 on the early endpoint from August 11, 2026, TCB-R20 on the standard endpoint from August 12, and TCB-R21 on the standard endpoint from February 10, 2027.

These are service policies and dates, not measurements of how quickly operators install firmware or how relying parties make acceptance decisions. The important evidential distinction is between a reference being available, a client requesting that reference, a platform being updated, and a verifier enforcing a rejection rule. This reading establishes the documented collateral-selection behavior and checks the dated claims in the draft; it does not establish deployment coverage or resistance to bypass.

## Key numbers
- Approximately 12 months: usual early-to-standard collateral interval (PCS availability).
- TCB-R22 early from 2026-08-11; TCB-R20 standard from 2026-08-12; TCB-R21 standard scheduled from 2027-02-10 (same section).

## Methods and limits
Documentation check, not an API execution or fleet audit. The dynamic webpage gives no publication date. No processor-table values, timeline image, firmware or deployed verifier were tested.
