---
type: source
kind: webpage
title: "Microsoft Purview Customer Lockbox"
author: ["Microsoft"]
publisher: "Microsoft Learn"
link: "https://learn.microsoft.com/en-us/purview/customer-lockbox-requests"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Microsoft Purview Customer Lockbox
**Provenance.** Official guide, fetched/read; revision 2025-02-03.

**Who is behind it.** Microsoft's service claim; no independent completeness test inspected.

## Facts

- "All actions performed by a Microsoft engineer are logged in the audit log" (workflow note). As of 2026-10-15; original promise for approved Lockbox work. ^f1
- Engineer records show "Microsoft Operator" and an empty Item field (Audit record for an action performed by a Microsoft engineer). Same date; original. They include action time, engineer-machine IP and activity. Approval records include approver IP, service account, operation and request GUID. ^f2
- Maximum access is "4 hours"; unanswered requests expire after 12 hours (FAQ). Same date; original. ^f3

## Views

- Microsoft recommends correlating audit activities with approval emails/history and cites SOC 1 coverage (FAQ); report tests were not inspected. ^v1

## Summary

Customers can export and search decisions and subsequent actions. The generic operator identity and absent item limit person/content attribution. Legal demands bypass this consent protection. This is stronger documented action visibility than Azure's request-event guide.

## Key numbers

- Four-hour maximum grant; twelve-hour unanswered-request expiry (^f3).

## Methods and limits

Documentation only; no real audit export or incident reconciliation. Condensed for source-reproduction limits.

## Reading — 2026-10-17 — codex-1 — gpt-6 (Codex)

**Provenance.** Reread the official Microsoft Purview page’s workflow and FAQ on October 17, 2026. This adds explicit distinct-person approval to the existing audit-record reading.

### Additional facts

- Lockbox requires another person to act on the request; “That second person can't be the requestor” (FAQ, How does Microsoft ensure no standing access?). As read October 17, 2026; original Microsoft process claim. The second person must be designated to approve content access, and privileges expire after the elevation. ^c1-20261017-mpa-f1
- The customer-facing workflow starts “After a Microsoft Support manager approves the request” before notifying the customer’s designated approver (Customer Lockbox workflow, step 5). Same reading date; original product workflow. Internal approval and customer approval are separate steps; the article does not require a second customer approver or a review of each subsequent command. ^c1-20261017-mpa-f2

### Methods and limits

No request counts, misconduct rate or breakglass-use series. This is the Microsoft 365/Purview route; do not import Azure’s exact exception or timing rules into it.
