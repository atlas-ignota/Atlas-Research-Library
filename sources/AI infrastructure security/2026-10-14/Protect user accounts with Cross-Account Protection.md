---
type: "source"
kind: "webpage"
title: "Protect user accounts with Cross-Account Protection"
author: ["Google"]
publisher: "Google for Developers"
link: "https://developers.google.com/identity/protocols/risc"
license: "CC BY 4.0 except where noted; code samples Apache 2.0"
accessed: "2026-10-14"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Credential revocation and delegated authority for AI agents"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Protect user accounts with Cross-Account Protection

## Provenance

Imported from `dot escher 2026-10-14/Protect user accounts with Cross-Account Protection - Receiver enforcement and missed events.md`. Two quoted fact blocks were checked against [Google documentation; last updated 2026-03-22, accessed 2026-10-14](https://developers.google.com/identity/protocols/risc). The importer read the cited passages.

## Who is behind it

Google documents its own identity-service integration. Authoritative about the stated interface, with provider incentives; no independent enforcement or latency study is supplied.

## Facts

- A sessions-revoked receiver is required to re-secure the account by "ending their currently open sessions" (Supported event types table). Original Google integration requirement, accessed 2026-10-14. Delivery alone does not perform the receiver's action. ^f1

- Events have "limited retries", so prolonged receiver downtime can permanently miss events (Duplicated and missed events). Original documented limitation, accessed 2026-10-14. ^f2

## Views

Google recommends responding according to the signed event type. The required receiver action and bounded retry policy support testing delivery and session termination separately; the inspected guide states no numerical confidence or shutdown-success rate. ^v1
