---
type: "source"
kind: "report"
title: "Accelerating the Adoption of Software and AI Agent Identity and Authorization"
author: ["Booth, Harold","Fisher, Bill","Galluzzo, Ryan","Roberts, Joshua"]
issued: "2026-02-05"
publisher: "NIST National Cybersecurity Center of Excellence"
link: "https://www.nccoe.nist.gov/sites/default/files/2026-02/accelerating-the-adoption-of-software-and-ai-agent-identity-and-authorization-concept-paper.pdf"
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

# Accelerating the Adoption of Software and AI Agent Identity and Authorization

**Provenance.** Parallel reader read the February concept paper and current project pages. PDF prints February; publication page supplies February 5. Parent wrote note; distinct from the shared initiative announcement.

**Who is behind it.** NIST NCCoE staff developing an enterprise identity demonstration. Primary agency proposal, without deployment-effectiveness evidence.

## Facts
- The objective is to "Link specific user identities to AI agents or software systems" (§1, printed p.6). Original project objective, as of February 2026. ^f1
- External-agent identification and access management "will not be addressed under this initial effort" (§3, p.7). Original scope boundary, same date. ^f2

## Views
- NIST proposes composing existing identity, delegated-access and logging standards, including OAuth/OIDC, SPIFFE/SPIRE, SCIM and NGAC, rather than inventing a universal new identity layer. It offers an implementation research direction, not a finalized requirement. ^v1

## Summary
The concept paper frames an enterprise problem: software and agents need identities, authorized access and records connecting them to users. It proposes a demonstration using existing standards, with an explicit boundary around externally owned agents.

**Lane interpretation.** A tenant can assign identities and enforce policy on the agents it creates; it has weaker leverage over arbitrary external clients. That difference is directly relevant to rogue deployments, which may operate outside cooperative providers.

A useful adoption test would distinguish publication of a concept, agreement on a project description, working demonstrations, reusable implementation guidance and operational deployments. These stages establish different things. Standards work may reduce interoperability cost without creating a mandatory registry or proving that an operator remains in control.

The concept's user-linking objective also requires scrutiny of the user identifier. A local employee account may be adequate for enterprise accountability while lacking portable proof of a legally verified principal. Those are questions to test against subsequent implementations, not measured defects in this paper.

For the candidate universal-attribution equilibrium, this is a promising building block and a scoped research program. It does not close the external-agent coverage problem identified in its own boundary.

## Key numbers
- February 2026 concept, publication page February 5.
- No deployment or attribution-performance measurement.

## Methods and limits
Draft concept and planned standards-based demonstration; external agents excluded (Fact 2). Full text wanted.

## Other versions and progress
[Project page](https://www.nccoe.nist.gov/projects/software-and-ai-agent-identity-and-authorization). September progress belongs in the log under AI Agent Standards Initiative - NIST, avoiding a duplicate note for the initiative.

## Library full text — 2026-10-14

Read the library full text. Complete February 2026 draft, cover plus ten printed pages, under NIST's government-information copying policy.
