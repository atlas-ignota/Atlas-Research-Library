---
type: "source"
kind: "webpage"
title: "Entrust: Action Items from June 2024 Report (Bug 1901270)"
author: ["Morton, Bruce","Entrust"]
issued: "2024-06-07"
publisher: "Mozilla Bugzilla"
link: "https://bugzilla.mozilla.org/show_bug.cgi?id=1901270"
accessed: "2026-10-17"
tier: 2
areas: ["AI security and control"]
topics: ["Certificate transparency, CA failures and trust enforcement"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Entrust: Action Items from June 2024 Report (Bug 1901270)

**Provenance.** Entrust's ongoing action register, found by following its consolidated response. Read progress tables, especially comment 14 (2024-11-26), and later closure-status claims. Raw HTML supplies absolute timestamps where the helper text displays relative ages. A separate [July 31 CA reply](https://groups.google.com/a/mozilla.org/g/dev-security-policy/c/LhTIUMFGHNw) was read for the audit-frequency commitment.

**Who is behind it.** Entrust staff report implementation to Mozilla and the community. “Complete” is a CA status declaration, not an independent effectiveness finding. Browser staff manage the thread's update schedule; that alone does not validate every action.

## Facts

- Comment 14 marks "Deploy pre-sign linting for TLS and S/MIME certificate types" as "Complete" (action row, as of 2024-11-26). Original CA completion claim; row alignment checked against the HTML action table. ^f1
- The same update marks ACME ARI implementation, incident tagging for immediate replacement indications, REST API notification and automated problem-report intake complete (technology rows). Exact action label: "Implement ARI with full support of the IETF draft for ACME ARI". Original CA claims, 2024-11-26. ^f2
- The stakeholder-conflict item concerning required public certificates and missed revocation timelines still has target "2025-01-15" in comment 14. Later table entries mark all actions complete; snapshot dates should therefore accompany status claims. Original CA register, November 2024 snapshot. ^f3
- In its separate July 31 public reply Entrust said it engaged Deloitte for WebTrust period audits "at least semi-annually" (Bruce Morton, audit paragraph). This is an announced engagement change, not evidence each later audit occurred or found every defect. Original CA statement, 2024-07-31. ^f4

## Views

- Entrust presents governance, resourcing, incident-stop procedures and linting as means of preventing recurrence. No measured pre/post incident rate or independently verified control efficacy is supplied by these progress tables. ^v1

## Summary

The register records concrete operational responses rather than only an apology or promise. It spans organizational authority, cross-functional change control, compliance tracking, stopping affected issuance, subscriber communication, linting and certificate replacement automation. Public updates expose changing targets and distinguish completed tasks from remaining work. The November snapshot, for example, declares technical controls complete while retaining a later target for the conflict between subscriber constraints and required revocation.

These records are evidence of what Entrust said it implemented under scrutiny. They do not by themselves show that response times improved or recurrence fell. More frequent audit engagements are another asserted change, but would require actual reports to verify delivery. Mozilla's decision separately assesses whether those commitments restored confidence.

## Key numbers

- Register opened 2024-06-07; examined snapshot 2024-11-26; remaining target 2025-01-15.
- Announced audit frequency: at least semiannual, 2024-07-31.

## Methods and limits

CA progress/status evidence, with dates and row alignment taken from the original HTML. It is not independently measured operational success. Later status must not be backdated to the November snapshot.
