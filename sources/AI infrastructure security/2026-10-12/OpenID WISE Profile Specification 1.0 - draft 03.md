---
type: source
kind: standard
title: "OpenID WISE Profile Specification 1.0 - draft 03"
author: ["Lombardo, J.","Sneeggen, D.","O'Dell, S.","Kasselman, P."]
issued: 2026-09-28
publisher: "OpenID Shared Signals Working Group"
link: "https://openid.github.io/ssf-wise-profile/"
report-number: "draft 03"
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

# OpenID WISE Profile Specification 1.0 - draft 03

**Provenance.** Found through parallel cross-provider search; read workload events and §§4.3–4.5. Draft 03, not a deployed-system result.

**Who is behind it.** Authors list AWS, Dendro Systems, CVS Health and Defakto Security. Industry workload-identity proposal.

## Facts

- Scope includes "AI agents" (§1). As of 2026-09-28; original draft. ^f1
- Credential rejection does not sever "a connection that is already established" (§4.4). Same date; original stated boundary. ^f2
- Connection termination is "best-effort" and needs workload-to-connection correlation (§4.4). Same date; original recommendation qualifier. ^f3

## Views

Authors recommend immediate appropriate compromise response, including credential rejection/isolation and terminating live connections where capable (§4.4). SHOULD requirements, without measured success or delay. ^v1

## Summary

WISE extends SSF to workload credential, lifecycle and federation events. It distinguishes preventing subsequent authentication from ending current connections. Authorized streams between trusted domains distribute events; participating receivers supply the response.

## Key numbers

Draft 03; no measured cross-provider shutdown performance.

## Methods and limits

Draft semantics; no adoption census or agent descendant-closure experiment. Mutable URL should be rechecked before implementation.
