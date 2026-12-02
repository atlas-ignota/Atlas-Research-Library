---
type: "source"
kind: "standard"
title: "AI Identity Management System"
author: ["Kasselman, Pieter","Lombardo, Jeff","Rosomakho, Yaroslav","Campbell, Brian","Steele, Nick","Parecki, Aaron"]
issued: "2026-09-15"
publisher: "IETF WIMSE Working Group"
link: "https://datatracker.ietf.org/doc/draft-ietf-wimse-aims/00/"
report-number: "draft-ietf-wimse-aims-00"
accessed: "2026-10-13"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Agent identity, delegation and accountable gateways"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
---

# AI Identity Management System

**Provenance.** Parallel reader read §§1–7, 10.4.1, 10.7–10.9 and 12–15 of the working-group Internet-Draft. Header metadata from Datatracker. Parent wrote note.

**Who is behind it.** Authors from Defakto Security, AWS, Zscaler, Ping Identity, OpenAI and Okta. Industry identity specialists with provider interests. WG document adoption means standards work has progressed; it is not an RFC or final requirement.

## Facts
- "AIMS does not refer to a single product, protocol, or deployment architecture." (§5, printed p.6). Original architecture scope, as of September 15, 2026. ^f1
- Participating "Agents MUST be uniquely identified" (§6, p.7). Original draft requirement, same date; no universal enrollment mandate follows. ^f2

## Views
- The authors compose workload identity, OAuth user delegation and shared signals, separating user authority from agent authentication. They recommend minimized claims and careful token logging (§§10, 12–15), with compliance policy left deployment-specific. ^v1

## Summary
AIMS describes a composition of identity and authorization mechanisms for agents. Short-lived, key-bound runtime credentials identify participating workloads; user delegation adds a separate authorization grant. Monitoring and lifecycle signaling complement issuance.

**Lane interpretation.** This advances the implementation vocabulary but does not provide a universal operator registry. A requirement that participants have unique identities is meaningful inside its declared system; it says little about clients that never participate.

The user/agent authentication distinction is particularly useful. A resource server can recognize an agent's client key while still needing proof that a user authorized the requested operation. Conversely, user authorization can exist without the resource server knowing which executing agent used it. A credible attribution design should preserve both links through delegation.

A practical test should include subagents, stale grants, lost keys and provider outages. It should measure request denial, credential revocation and execution termination as separate outcomes. None can be inferred merely from short lifetimes. This is this lane's evaluation proposal, not a benchmark in the draft.

For privacy, measure disclosure across token issuance, introspection and audit storage. The standards milestone is valuable evidence of coordinated work; population adoption and legally verified operator coverage remain separate questions.

## Key numbers
- Working-group draft 00, September 15, 2026.
- No deployment counts or attribution accuracy measured.

## Methods and limits
Architecture/guidance, partial reading as specified above. Policy/compliance criteria outside scope; no banking-KYC requirement. Full text wanted.

## Other versions
Replaces individual draft-klrc-aiagent-auth, not a separate work retained here.
