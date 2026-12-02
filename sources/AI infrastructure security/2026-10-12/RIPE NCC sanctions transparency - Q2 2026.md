---
type: "source"
kind: "report"
title: "RIPE NCC Quarterly Sanctions Transparency Report (Q2 2026)"
author: ["RIPE NCC"]
issued: "2026-05-01"
publisher: "RIPE Network Coordination Centre"
link: "https://www.ripe.net/publications/docs/ripe-857/"
report-number: "RIPE-857"
accessed: "2026-10-12"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Bulletproof hosting and enforcement durability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# RIPE NCC Quarterly Sanctions Transparency Report (Q2 2026)

**Provenance.** Primary registry report found while examining whether sanctions remove hosting connectivity. Read Introduction and the table's as-of date directly.

**Who is behind it.** The regional Internet registry based in the Netherlands, reporting its own compliance policy. Its institutional purpose favors continuity of Internet resource administration; this is not an independent audit of routing or any named host.

## Facts

- When applicable EU sanctions affect a holder, "we freeze the registration (not the use)" (Introduction). As of this May 1, 2026 policy report; original description. New acquisitions and transfers are restricted. ^f1
- RIPE says "we do not deregister their resources" or end members' standard service agreements (Introduction). Same date; original policy. This does not certify that any particular upstream continues routing them. ^f2
- RIPE states it is "under no obligation to comply with US sanctions", while banks' requirements affect invoicing and payments (Introduction). Same date; original account of the distinction between EU compliance and banking constraints. ^f3

## Views

- No recommendation for rogue-AI intervention is made. The policy preserves existing resource use while limiting registry transactions; that boundary should inform, rather than substitute for, a connectivity-enforcement assessment. ^v1

## Summary

This report explains why an asset freeze should not automatically be interpreted as address-space revocation. RIPE describes restrictions on registration transactions while preserving existing registrations and service agreements. Those are administrative controls over resources, rather than a statement that packets are being blocked.

The distinction matters for hosting enforcement. A business may face severe restrictions on payment and acquisition of additional resources yet still have usable existing addresses. Conversely, a provider or transit network may independently terminate connectivity even though the registry entry remains present. Registry status and observed routing therefore require separate evidence.

The report identifies one dependency to examine during a rogue-deployment incident. Responders should establish what the actual registry action does, which network operators carry the workload, and whether the host can continue useful computation after losing external connectivity. A listing or registration freeze alone cannot certify the outcome.

The document is a dated policy and status snapshot. Its tables are explicitly as of April 7, 2026, despite the quarter appearing in its title. It should not be read as an October inventory of every sanctioned resource holder. The source also discusses banking effects of US sanctions, which are distinct from its direct EU legal obligations.

No named host's availability, GPU inventory or workload termination is measured. The useful result is the boundary between an administrative restriction and a technical stop, not a general claim that sanctions are ineffective.

## Key numbers

- Publication May 1, 2026; tables as of April 7, 2026 (Publication date; Summary of Changes).
- No notice-to-disconnection or workload-stop duration is reported.

## Methods and limits

Registry self-report of policy and aggregated resource status. Does not identify confidential holders, independently measure BGP announcements or prove any provider's cooperation.
