---
type: source
kind: webpage
title: "Anatomy of an Access Approval request"
author: ["Google Cloud"]
publisher: "Google Cloud Documentation"
link: "https://docs.cloud.google.com/assured-workloads/access-approval/docs/approval-request-details"
accessed: 2026-10-15
license: "CC BY 4.0; code samples Apache 2.0"
tier: 3
areas: ["AI security and control"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Anatomy of an Access Approval request
**Provenance.** Official request schema and historical-status guide; fetched and read, revision 2026-10-13.

**Who is behind it.** Provider-authored semantics; no customer case or audit results.

## Facts

- "Approving access for a given resource also grants access to any child resources" (Request fields). As of 2026-10-15; original scope rule. Requests contain resource, request time, expiry, office and physical location constraints, and reason. ^f1
- A historical request "mentions the status and the response time" (Historical Access Approval requests). Same date; original. States include pending, approved, dismissed, expired, policy-approved, and auto-approved. ^f2
- Auto-approved accesses concern "a production outage investigation or a legal request" (Status of an access request). Same date; original. Google says such accesses previously did not trigger approval requests; they are now recorded in history and "generate the usual set of Access Transparency logs", subject to the product exclusions. ^f3

## Views

- No empirical assessment.
