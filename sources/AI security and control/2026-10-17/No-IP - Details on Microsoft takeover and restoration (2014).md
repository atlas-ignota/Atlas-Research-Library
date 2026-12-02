---
type: "source"
kind: "post"
title: "Update: Details on Microsoft Takeover"
author: ["Goguen, Natalie"]
issued: 2014-07-10
publisher: "No-IP"
link: "https://blog.noip.com/microsoft-takedown-details-updates"
accessed: 2026-10-17
tier: 2
areas: ["AI security and control"]
topics: ["Blocking errors, appeals and service restoration"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Update: Details on Microsoft Takeover

**Provenance.** No-IP's July 10 retrospective, read from helper text. Article only; user comments were excluded as evidence. Checked against Microsoft's original statement and July 9 update.

**Who is behind it.** Goguen is No-IP's marketing manager. The affected company has operational knowledge and substantial commercial/litigation interests. Its scale and recovery claims are provider-reported, without an independent outage census.

## Facts

- June 30 execution reportedly made "nearly 5 million hostnames" dark and "1.8 million customer websites and devices" unreachable (How did this happen?). These overlap; endpoints are not unique customers and must not be added to hostnames. ^f1
- No-IP says Microsoft cited "22,000 hostnames" as abusive; its abuse team found only an unspecified fraction still active (Why did this happen?). This is not an independently adjudicated innocent/abusive split or a false-positive rate. ^f2
- "22 of the domains" were returned July 2 (Domains begin to be restored). Original No-IP operational account. ^f3
- "On July 3rd" the final domain returned (same section). Returning parent domains does not establish that every underlying malicious hostname was reinstated. ^f4
- Service reportedly normalized "within 24 hours" after domains pointed back to No-IP nameservers, with DNS propagation cited as the delay (same section). This is provider-reported actual normalization, without per-user tail measurements. ^f5

## Views

- No-IP argues that ordinary abuse reporting could have removed malicious hostnames without the broad seizure. It disputes Microsoft's July 1 restoration claim and calls the action overreaching. This is the affected party's assessment; the run did not inspect court exhibits or validate every hostname. ^v1

## Summary

This source separates the scale of disrupted identifiers from the dates control returned. Microsoft's purportedly narrow objective required routing all other traffic through its infrastructure. No-IP attributes the broad outage to failed handling of the normal query volume. The account also describes a lag after legal/administrative control returned, because cached DNS data persisted.

Its large counts do not create a representative enforcement error rate. The 22,000 alleged abusive hostnames, nearly five million dark hostnames and 1.8 million websites/devices are different, incompletely audited populations. Their ratios should not be presented as the proportion of enforcement actions proved wrong. The useful recovery evidence is the separate July 2 and July 3 return of parent domains and reported normalization within 24 hours afterward.

## Key numbers

Nearly 5 million hostnames; 1.8 million endpoints; 22 domains returned July 2 and final domain July 3; normalization within 24 hours of re-pointing (^f1, ^f3–^f5).

## Methods and limits

Affected-provider incident retrospective. No independent count validation, case-level innocence adjudication, global recovery probes or representative denominator. Its loose June 30 court-order date differs from Microsoft's June 26 grant date; distinguish order from execution. No affirmative redistribution license established for complete article reproduction.
