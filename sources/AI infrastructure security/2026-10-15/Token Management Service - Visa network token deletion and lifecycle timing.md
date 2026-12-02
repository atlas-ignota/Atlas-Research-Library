---
type: source
kind: webpage
title: "Token Management Service Developer Guide"
author: ["Visa"]
publisher: "Visa"
link: "https://developer.visaacceptance.com/docs/vas/en-us/tms/developer/all/rest/tms.html"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Credential revocation and delegated authority for AI agents"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Token Management Service: Visa network token lifecycle

**Provenance.** Visa Acceptance Solutions/Cybersource guide fetched with `fetch-source`. Read network-token terms, lifecycle timing/status and deletion endpoint. Retrieved revision list includes 26.10.01. Related agent guide explicitly uses TMS; applicability of every general TMS operation to each VIC integration is not established.

**Who is behind it.** Visa's general multi-network token-management documentation; no independent latency measurement.

## Facts
- Issuers can send lifecycle changes to card brands in real time or batches; TMS then notifies customers in real time. "timelines will vary by issuer" (Network Token Life-Cycle Management). Original, as read 2026-10-15. ^f1
- Suspension is reversible: "Merchants should not send authorizations on suspended tokens." Deletion is a "final state"; account closure or cardholder instruction may cause it (network-token statuses). Original, as read 2026-10-15. ^f2
- Partners, merchants and acquirers can delete using `DELETE https://api.visaacceptance.com/tms/v2/tokenized-cards/{tokenizedCardId}`; success returns empty "HTTP 204 No Content" (Delete a Network Token). Original, as read 2026-10-15. ^f3
- Network-token terms permit Visa/the relevant network to request deletion; the recipient owes "commercially reasonable efforts", without an explicit delay bound (Limitations on Use of Card Network Tokens). Original, as read 2026-10-15. ^f4

## Views
- Lane assessment: real-time downstream notifications do not imply real-time upstream issuer changes or prove already-authorized payments stop. ^v1

## Summary
TMS has explicit network deletion and status changes. Its timing description preserves an issuer-dependent/batch stage. Notification delivery, token state and payment capture are separate endpoints.

## Key numbers
- HTTP 204 indicates successful deletion; no numerical suspension/deletion SLA (deletion endpoint; f3).

## Methods and limits
General credentials-on-file lifecycle, not a VIC-specific emergency-stop contract. No old-cryptogram, in-flight authorization or clearing semantics supplied.
