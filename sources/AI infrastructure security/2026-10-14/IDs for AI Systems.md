---
type: "source"
kind: "paper"
title: "IDs for AI Systems"
author: ["Chan, Alan", "Kolt, Noam", "Wills, Peter", "Anwar, Usman", "de Witt, Christian Schroeder", "Rajkumar, Nitarshan", "Hammond, Lewis", "Krueger, David", "Heim, Lennart", "Anderljung, Markus"]
issued: 2024-06-17
publisher: "arXiv"
link: "http://arxiv.org/abs/2406.12137"
doi: "10.48550/arXiv.2406.12137"
arxiv: "2406.12137"
accessed: 2026-10-14
license: "https://creativecommons.org/publicdomain/zero/1.0/"
tier: 1
areas: ["AI infrastructure security"]
topics: ["AI deployments outside operator control", "Agent identity, delegation and accountable gateways"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: preprint
---

# IDs for AI Systems

**Provenance.** Parallel reader read [v3 HTML](https://arxiv.org/html/2406.12137v3) and PDF, including verification, adoption and risk sections. User's specified lead; parent wrote this note. First submission June 17; examined revision October 28, 2024. Bibliography copied from tool metadata; bib/retraction checks could not run.

**Who is behind it.** Governance, AI and law researchers affiliated with GovAI, Mila, Toronto, Oxford, Cambridge and the Cooperative AI Foundation. A conceptual governance proposal; its organizational expertise strengthens direction, not empirical effectiveness claims.

## Facts
- The framework separates factual truth from authentic presentation: "Accuracy is not the same as verifiability" (§3.3, PDF p.7). Original design distinction, as of v3 October 28, 2024; issuer trust and attribute accuracy remain outside scope. ^f1

## Views
- Chan et al. warn "IDs could be lent" (§7.4, p.13), alongside copying contexts, identity discrimination and service tracking. These are anticipated attack/risk mechanisms, not measured rates. ^v1
- The authors favor limited experiments rather than blanket denial: "However, instances without IDs should still be allowed to access services." (§1.1, p.4). They reason consequential interactions may create adoption incentives while preserving access. ^v2

## Summary
The paper proposes identifying AI-system instances, such as sessions, and making associated information available to counterparties. User identity can be an optional attribute, potentially restricted to authorities. The framework considers incentives and technical verification without claiming a deployed universal system.

**Lane interpretation.** An authentic credential can still contain an inaccurate claim, and a recognizable instance can still operate through a borrowed or compromised identity. A universal-attribution design therefore needs a trust model for the issuer and procedures for investigating the principal behind the credential.

These properties can coexist but are not interchangeable. The paper's permissive stance on non-ID access also matters strategically: its proposal should not be cited as endorsement of requiring credentials for all computation or web access.

A useful experiment would select a consequential gateway, define its actual denominator of interactions, and compare identity-lending, context-copying and ordinary self-hosted use. It should report which requests remain attributable after misuse and which legitimate users lose access. That is this lane's proposed evaluation, not an experiment in the paper.

## Key numbers
- No original adoption, coverage or evasion-rate measurement in the reviewed work.
- v3 dated October 28, 2024; first submission June 17 (arXiv metadata).

## Methods and limits
Conceptual framework and examples, not implementation validation. Cryptographic verifiability does not independently establish attribute accuracy (Fact 1). Open text deserves retention; full text wanted because fetch-source is unavailable to Codex.

## Other versions
[RegML workshop PDF](https://openreview.net/pdf/4681ee57dce0e0b8dc718e498cdd590af1ad3c81.pdf), same work; not separately read in full. See companion [[Visibility into AI Agents]] for monitoring/logging.

## Library full text — 2026-10-14

Read the library full text. Complete 25-page arXiv v3 under CC0; version date differs from the work's initial issue date.
