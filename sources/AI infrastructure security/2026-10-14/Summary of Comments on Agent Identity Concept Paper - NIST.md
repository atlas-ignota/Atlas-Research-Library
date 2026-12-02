---
type: "source"
kind: "report"
title: "Summary of Comments on the Concept Paper"
author: ["NIST National Cybersecurity Center of Excellence"]
publisher: "NIST NCCoE"
link: "https://pages.nist.gov/nccoe-ai-identity/summary-of-comments.html"
accessed: 2026-10-14
tier: 1
areas: ["AI infrastructure security"]
topics: ["Agent identity, delegation and accountable gateways"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
license: "US government work; public domain (https://www.nist.gov/copyrights-disclaimers)"
---

# Summary of Comments on the Concept Paper

**Provenance.** Parallel reader read NIST's summary, released in the September 29 progress announcement. Summary itself prints no publication date; issued omitted. Parent wrote note.

**Who is behind it.** NIST synthesizes public submissions; named commenter views cannot be recovered from the summary alone. Gemini assisted editing, with NIST stating authors verified the content. Primary agency synthesis, not an empirical attack study or a survey with a representative sampling frame.

## Facts
- NIST reports "over 600 responses received" (Introduction). Original consultation count, as of the September 2026 release; responses are not a measured adoption population. ^f1

## Views
- NIST's synthesis warns of "anti-patterns such as impersonation and credential sharing" (Agentic Deployment Models), including external agents using browsers or existing user credentials. This is a synthesized concern, not attributed here to a named individual. ^v1
- The privacy concerns include "Loss of Anonymity, User Profiling, Data Leakage, and Overcollection" (Privacy). NIST summarizes risks from static identifiers, signed intent and detailed logs, and recommendations for minimization and privacy-preserving proofs. ^v2

## Summary
The consultation favors building on existing identity standards while documenting harder questions about external agents, delegation across trust boundaries, usability and privacy. It does not present a completed standard or measured evasion rates.

**Lane interpretation.** The main policy choice is not simply whether to issue IDs. It is what a service must learn, who is allowed to resolve an identity, how long records survive, and what happens when a user cannot obtain or maintain a credential.

Consent and usability also affect the intended enforcement boundary. A system that repeatedly interrupts legitimate delegation may encourage users to share broad credentials, undermining the attribution the system seeks to establish. The test should therefore measure both authorized completion and avoidance of the intended identity path. That is a proposed evaluation, not a result from these submissions.

For privacy, inspect records at issuers, agents, resource providers and incident investigators separately. Selective disclosure to one party cannot establish privacy across the entire chain. For operator accountability, examine whether delegation remains attributable across subagents and administrative domains. The summary's unresolved cross-boundary questions are especially relevant to agents built from several services.

The next concrete evidence to seek is the project's implementation design and tests, including externally owned agents. A consultation count cannot substitute for those outcomes.

## Key numbers
- More than 600 responses (Introduction; Fact 1).
- No reported deployment/evasion measurements.

## Methods and limits
Editorial synthesis of public comments; anonymous contributor claims are assessments. Draft project description remains a next step. Full text wanted.

## Library full text — 2026-10-14

Read the library full text. All substantive comment-summary sections plus the AI-use disclaimer; source chart alt text retained with an extraction caveat.
