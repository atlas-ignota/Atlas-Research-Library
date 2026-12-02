---
type: source
kind: judgment
title: "In the Matter of Intrado Safety Communications, Inc. — Order and Consent Decree"
author: ["Federal Communications Commission"]
issued: 2021-12-17
publisher: "Federal Communications Commission"
link: "https://docs.fcc.gov/public/attachments/DA-21-1541A1.pdf"
report-number: "DA 21-1541; EB-SED-21-00032070"
accessed: 2026-10-19
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["911 outages, provider reliability duties and enforcement"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# In the Matter of Intrado Safety Communications, Inc. — Order and Consent Decree

**Provenance.** FCC adopting order and attached negotiated consent decree, read factual background and settlement/compliance provisions. Found through the FCC's December 17, 2021 settlement announcement. Related same-event record: [[FCC - Lumen September 2020 outage consent decree 2021]].

**Who is behind it.** FCC Enforcement Bureau and Intrado Safety Communications. The decree rests on company responses and stipulated facts, which Intrado accepts for purposes of settlement (§14). Distinguish the regulated subsidiary from its parent Intrado Life & Safety (ILS), whose network supplied the routing functions.

## Facts

- The outage began September 28, 2020 at "6:30 pm ET" and ended at "7:47 pm ET", a duration of "one hour and 17 minutes" (Consent Decree §5, printed p.2; PDF p.4). Original settlement findings from Intrado's inquiry responses. These are service-outage endpoints, not investigation dates. ^f1
- Preparatory installation of two Global Traffic Managers led to "an undocumented synchronization condition" and "overwriting of the existing domain name server (DNS) configurations" in production (§5, decree p.2). ILS bypassed the GTMs to end the outage. Original stipulated factual account, September 2020 event; vendor-linked prior testing did not detect the condition (§6, p.3). ^f2
- The event "impacted ten states" and caused "the failure of over two thousand 911 calls on Intrado’s network" (§7, decree p.3; PDF p.5). Original company-derived count adopted in the decree, not a count of unique callers or an estimate of injuries. ^f3
- Intrado notified affected PSAPs "more than thirty minutes after the 911 Outage was discovered" (§7, decree p.3). Original stipulated notification failure for this event. ^f4
- On December 17, 2021 the FCC adopted the decree and terminated the investigation; Intrado would "pay a $1,750,000 settlement amount" (Order §1, PDF p.1). Original legal outcome; an agreed amount, not independently verified Treasury receipt. ^f5
- The compliance plan requires test-program review within 90 days and PSAP-notification-plan implementation within 120 days (§16(b), decree p.5). Compliance reports are required at "one hundred and twenty (120) calendar days" and 12, 24 and 36 months after the defined Effective Date (§18, decree p.6). Original prospective obligations, not evidence the reports or remediation were completed. ^f6

## Views

- FCC/Intrado frame the corrective program around identifying, protecting against, detecting, responding to and recovering from 911 risks (§16(b), decree pp.4–5). Laboratory tests must cover new elements and upgrades; the record gives a mechanism and required process, not a measured recurrence reduction. ^v1

## Summary

Intrado's regulated subsidiary depended on its parent's NG911 network. During preparation for a later equipment introduction, new traffic managers unexpectedly synchronized with production equipment and overwrote DNS configuration. The resulting routing failure lasted 77 minutes until the traffic managers were bypassed. The decree records more than two thousand failed calls on Intrado's network across ten states, plus late notification to affected public-safety answering points.

The investigation ended with an adopting order on December 17, 2021 and a $1.75 million agreed settlement. The corrective obligations address the specific gap: review procedures for error-prone operations, revise laboratory testing of both new equipment and upgrades, incorporate relevant best practices, and implement a notification system able to reach PSAPs on time. The plan also assigns a senior compliance officer, training and periodic reports.

This is one failure propagated through contractual relationships. Lumen's separate decree concerns the same parent-network incident and its own downstream transmission duties. Its failed-call language should not be added to Intrado's figure without a reconciliation of overlap. The compliance deadlines show what was ordered; they do not demonstrate field validation of the fixes or establish that every required report was filed.

## Key numbers

- 6:30–7:47 p.m. ET, September 28, 2020; 77 minutes (§5); fact f1.
- Ten states and over 2,000 failed calls on Intrado's network (§7); fact f3.
- $1,750,000 agreed December 17, 2021 (Order §1); fact f5.

## Methods and limits

Original negotiated enforcement record relying on sworn operator submissions. No unique-caller denominator, outcome census or independent reproduction. Page numbering restarts in the attached decree, so both decree and PDF page labels are distinguished.
