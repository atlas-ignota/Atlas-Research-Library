---
type: source
kind: webpage
title: "Understanding and using Access Transparency logs"
author: ["Google Cloud"]
publisher: "Google Cloud Documentation"
link: "https://docs.cloud.google.com/assured-workloads/access-transparency/docs/reading-logs"
accessed: 2026-10-15
license: "CC BY 4.0; code samples Apache 2.0"
tier: 1
areas: ["AI security and control"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Understanding and using Access Transparency logs
**Provenance.** Official schema and interpretation guide, found through the Access Transparency overview; fetched and read. Revision dated 2026-10-13, not an original publication date.

**Who is behind it.** Google documents its own service. The page describes interfaces and intended audit uses; it supplies no independent measurement of capture completeness.

## Facts

- Customers can delegate review to a user or group with the "Private Logs Viewer role" (Viewing Access Transparency logs). As of 2026-10-15; original documentation. The guide supports SIEM integration, log metrics and alerts. ^f1
- Records include affected resource/method, product, reason and ticket detail, accessor employing entity, office and physical country, job family, permission type, log-only flag, event/operation IDs, log-written and pipeline-received timestamps, and linked approval-request names when enabled (Log field descriptions; example: "principalEmployingEntity"). Same date; original schema. It lists no individual employee identifier; country may be unknown or generalized. ^f2
- A DATA_READ permission "is not confirmation that Customer Data was accessed" (Values for permissionDetails fields). Same date; original qualification. Permission types report the maximum permission present, rather than the minimum actually needed for that operation. ^f3
- The job-family value "Support Agent" identifies an AI support agent, for which office and physical countries are unavailable (Log field descriptions, principalJobTitle). Same date; original schema. This current record stream is therefore not exclusively human. ^f4

## Views

- Google recommends integrating these records into existing security monitoring to automate audits of its personnel (Access Transparency logs in detail); no effectiveness estimate or confidence interval. ^v1

## Summary

The feed gives a customer concrete objects to compare with a provider's explanation: which resource, which operation, which support case or other justification, and which approval authorized it. It can expose a support access to the wrong product, location, or resource. It also supplies enough identifiers to connect administrative accesses belonging to the same justification.

The field meanings constrain the conclusions. The timestamp is when the log was written; receiveTimestamp describes pipeline receipt. An event justification ID can cover multiple accesses and is not a unique human identity. DATA_READ records permission to reach customer content, not proof that particular content was read. Google also now documents AI support agents in this schema. An investigator should therefore preserve the original record and interpret its fields before turning it into a narrative of employee behavior.

Customers can operate the review or delegate it to auditors through log permissions and exports. This page does not describe a cryptographic checkpoint, independent witness, source-instrumentation test, or experiment reconciling every actual administrative action to the feed. See [[Google Access Transparency - Exclusions]] for explicit omissions and [[Verify Google connections to the GKE control plane]] for a narrower operational reconciliation procedure.

## Key numbers

- No capture rate, delivery SLA, or measured false-negative rate is supplied in this guide.
- Up to two permissionType details per entry (Log field descriptions); not a count of actual data reads.

## Methods and limits

Read schema and examples, without customer credentials or endpoint testing. Field presence is documented capability, not observed deployment output.
