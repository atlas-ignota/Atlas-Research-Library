---
type: "source"
kind: "post"
title: "Cross-Tenant Impersonation: Prevention and Detection"
author: ["Okta Defensive Cyber Operations"]
issued: "2023-08-31"
publisher: "Okta Security"
link: "https://sec.okta.com/articles/2023/08/cross-tenant-impersonation-prevention-and-detection/"
accessed: "2026-10-17"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Compromised incident-response channels and identity trust"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Cross-Tenant Impersonation: Prevention and Detection

**Provenance.** Read full original vendor advisory through fetch-source (downloads/036d1a7e9675319d.txt), following references in MGM coverage. Page header says August 31, 2023; change log calls September 1 original publication. Read version 1.2, March 8, 2024.

**Who is behind it.** Okta investigators describe customer incidents while recommending their platform's controls. Customers, raw logs and a population denominator are undisclosed.

**As-of basis.** Unless an observation date is specified, the following describes the source as published or reaffirmed on 2023-08-31.

## Facts

- Multiple U.S. customers reported callers seeking to "reset all Multi-factor Authentication (MFA) factors" for privileged users (opening). Original vendor observation covering July 29–August 19, 2023 indicators; not a numeric success rate. ^f1
- Compromised administrators configured "a second Identity Provider" to impersonate other users (Tactics, Techniques and Procedures). Original incident synthesis; password possession or delegated-authentication manipulation preceded the calls. ^f2

## Views

- Okta recommends visual help-desk verification and "require dual authorization for JIT (just-in-time) access" to elevated roles (Prevention). This two-person recommendation concerns privilege elevation, not every telephone reset. No tested effect is reported. ^v1
- It also recommends phishing-resistant enrollment/recovery, restricted help-desk permissions and alerts on factor resets (Prevention; Detection and Response). ^v2

## Summary

The advisory connects social manipulation at recovery with federation-based impersonation after entry. Its updated controls make administrators reauthenticate sensitive actions, constrain recovery networks and limit help-desk authority over privileged users. It does not name MGM or establish that the same complete sequence occurred there; its tracked indicator period predates MGM's public September incident.

## Methods and limits

Anonymized operational synthesis. No attempted-call count, customer count or comparison of deployed verification procedures. Visual verification is recommended, not demonstrated robust against deepfakes.
