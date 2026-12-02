---
type: source
kind: report
title: "AWS Outage Impacting EHR, Patient Portal, eRx & Third-party Vendors"
author: ["AdvancedMD"]
issued: 2025-10-20
publisher: "AdvancedMD Status"
link: "https://status.advancedmd.com/incidents/14hppnjrxng9"
accessed: 2026-10-16
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Cloud control-plane failures and recovery validation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# AWS Outage Impacting EHR, Patient Portal, eRx & Third-party Vendors

**Provenance.** Original health-software provider incident history read in valid fetch-source text, found via an incident aggregator and followed to the original.

**Who is behind it.** AdvancedMD reports its own applications and unnamed partners' condition. It has direct service knowledge but supplies no practice/patient count, care-harm measure or independent verification.

## Facts
- EHR login problems were linked to AWS at 09:32 MDT; at 11:22, "EHR Login Issue Resolved" while portal and partner disruptions persisted (updates). As of 2025-10-20; original operator account. ^f1
- At 11:55, "Clients and patients are now able to access the AdvancedMD Patient Portal." (Monitoring). As of 2025-10-20; original recovery claim. ^f2
- At 14:03 its own applications were healthy but "telehealth and ePrescribing partners" remained degraded (Update). As of 2025-10-20; operator repeating reports from unnamed partners, not independently read. ^f3

## Views
- AdvancedMD emphasizes coordinating dependencies and continued monitoring, without claiming a successful alternate-cloud or manual clinical fallback. ^v1

## Summary
Healthcare-function recovery was staggered. Restored EHR and portal access did not mean restored prescribing/telehealth dependencies, so provider application health is an inadequate end-to-end service endpoint.

## Key numbers
- MDT: first investigation 09:13; EHR recovery report 11:22; portal 11:55; partner impairment still reported 14:03; incident closed 17:31.

## Methods and limits
Status communications, not measured onset or universal downtime. No evidence here of hospital closure, cancelled treatment, missed prescriptions or patient outcomes. Its broad AWS-global wording should not replace AWS's more precise regional/cross-region review.
