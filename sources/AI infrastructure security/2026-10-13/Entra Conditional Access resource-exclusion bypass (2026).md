---
type: source
kind: post
title: "Bypassing Conditional Access policies that have a resource exclusion"
author: ["Mollema, Dirk-jan"]
issued: 2026-06-22
publisher: "dirkjanm.io"
link: "https://dirkjanm.io/bypassing-conditional-access-with-resource-exclusion/"
accessed: 2026-10-13
license: "CC BY 4.0"
tier: 3
areas: ["AI infrastructure security"]
topics: ["AI infrastructure identity and supplier compromises"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Bypassing Conditional Access policies that have a resource exclusion

**Provenance.** Original researcher account; scope-enforcement demonstration, documented-mitigation bypass and fix sections read.

**Who is behind it.** Identity-security researcher and trainer, working with Fabian Bader; client cases are unnamed.

## Facts

- Undocumented first-party behavior allowed "listing the service principals in the tenant" (The scope is a lie) despite limited scopes. As of June 2026; original demonstration with valid credentials and a resource exclusion. ^f1
- Enabling baseline enforcement makes the "CA policy bypass stops working" (The fix). As of June 22, 2026; original before/after report, not independent replication. ^f2

## Views

- Mollema recommends enabling the new enforcement rather than retaining legacy behavior; no formal confidence interval. ^v1
