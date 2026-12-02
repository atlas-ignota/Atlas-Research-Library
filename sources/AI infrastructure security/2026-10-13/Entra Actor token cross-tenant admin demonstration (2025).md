---
type: source
kind: post
title: "One Token to rule them all - obtaining Global Admin in every Entra ID tenant via Actor tokens"
author: ["Mollema, Dirk-jan"]
issued: 2025-09-17
publisher: "dirkjanm.io"
link: "https://dirkjanm.io/obtaining-global-admin-in-every-entra-id-tenant-with-actor-tokens/"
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

# One Token to rule them all - obtaining Global Admin in every Entra ID tenant via Actor tokens

**Provenance.** Original researcher account; tenant demonstration, practical-abuse limits, telemetry and disclosure timeline read.

**Who is behind it.** Independent identity-security researcher and commercial red-team trainer; demonstrated own authorized tenants, not victim production tenants.

## Facts

- The cross-tenant test returned data: "Azure AD Graph happily returned the data I requested" (The fatal flaw). As of July 2025; original authorized test, CVE-2025-55241. ^f1
- Testing used "my own tenants" (Practical abuse). Fix pushed July 17, with further token-issuance restrictions August 6 (Disclosure timeline). Original researcher report; vendor advisory rendered only a JavaScript prompt. ^f2

## Views

- Mollema judges legacy actor-token design amplified a validation flaw; global attack scope and national-cloud implications extend beyond his tests. ^v1
