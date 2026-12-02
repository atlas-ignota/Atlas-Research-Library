---
type: source
kind: standard
title: "OpenID Shared Signals Framework Specification 1.0"
author: ["Tulshibagwale, A.","Cappalli, T.","Scurtescu, M.","Backman, A.","Bradley, J.","Miel, S."]
issued: 2025-08-29
publisher: "OpenID Foundation"
link: "https://openid.net/specs/openid-sharedsignals-framework-1_0.html"
accessed: 2026-10-12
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

# OpenID Shared Signals Framework Specification 1.0

**Provenance.** Read published SSF 1.0 subject handling and event-processing requirements after cross-provider searches.

**Who is behind it.** Shared Signals Working Group; authors list SGNL, Okta, Coinbase, Amazon, Yubico and Cisco. Industry interoperability standard.

## Facts

- Event exchange operates "between cooperating peers" (Abstract). As of 2025-08-29; original specification. ^f1
- Deployment-specific processing ranges from "informational input" to "mandatory enforcement" (§4.1.5). Same date; original normative flexibility. ^f2
- Subjects include "human or robotic principals" (§2). Same date; original scope. ^f3

## Views

No mandatory universal shutdown behavior or quantitative completion assurance appears in the read requirements. **Library inference:** authentic delivery and receiver policy enforcement need distinct evidence. ^v1

## Summary

SSF profiles security-event tokens, subjects, stream discovery/management and delivery between enrolled participants. It can support revocation coordination, but implementations choose their processing obligations.

## Key numbers

Version 1.0; no measured takedown duration supplied.

## Methods and limits

Standard reading; not a deployment census. Subject matching, receiver enrollment and actual enforcement remain integration questions.
