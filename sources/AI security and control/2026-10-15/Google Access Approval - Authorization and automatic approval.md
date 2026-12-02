---
type: source
kind: webpage
title: "Overview of Access Approval"
author: ["Google Cloud"]
publisher: "Google Cloud Documentation"
link: "https://docs.cloud.google.com/assured-workloads/access-approval/docs/overview"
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

# Overview of Access Approval
**Provenance.** Official Access Approval overview, fetched and read; revision 2026-10-13.

**Who is behind it.** Google describes its own authorization service. Claims of enforcement and integrity were not independently tested here.

## Facts

- "Each approval request is cryptographically signed and verified to ensure its integrity" (Overview). As of 2026-10-15; original design claim. Active approvals are revocable; signing may use a Google-managed key or a customer key through Cloud KMS/Cloud EKM. ^f1
- "Access Transparency's exclusions" also apply (Access Approval exclusions). Same date; original scope. Consent covers enrolled supported services; enabling Access Transparency is a prerequisite. ^f2
- For time-sensitive outages, a request may be "automatically approved without the customer's action" and recorded as auto approved (Access Approval exclusions). Same date; original. Auto-approval is disabled for EU Data Boundary with Access Justifications and Sovereign Controls by Partners workloads. ^f3

## Views

- Google warns that waiting for consent increases support response time and recommends caution for workloads needing high availability and rapid support (note following signing-key discussion). No quantified tradeoff. ^v1

## Summary

Access Approval adds a customer decision before covered provider access and a historical record of approved, dismissed, revoked and expired requests. Its cryptographic signature authenticates the approval request. A customer can retain that signed object and compare it with later access events, strengthening an argument about whether a particular authorization existed and what it covered.

The authorization boundary inherits Access Transparency's exclusions and selected-service scope. Emergency auto-approval is a documented state, so a recorded approved access is not necessarily one to which a customer consented. Special sovereign configurations disable that route. Customer-managed or externally managed signing keys permit a stronger authorization arrangement, with Key Access Justifications offering context for key use.

**Library inference.** Authenticating an approval does not demonstrate that every subsequent data read was recorded, that all access routes passed this control, or that the stated justification was true. Those questions require enforcement-path and capture testing. [[Google Access Approval - Request fields and exceptional access]] records the history fields, and [[Google Access Approval - Signature verification]] explains the signature's exact evidentiary scope. No public witness or append-only access-log protocol is specified in this overview.

## Key numbers

- No measured coverage, bypass frequency, or response-time cost is published.

## Methods and limits

Product design documentation only; no keys, approval requests or actual logs were tested.
