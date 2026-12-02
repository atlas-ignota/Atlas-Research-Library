---
type: "source"
kind: "paper"
title: "Authenticated Delegation and Authorized AI Agents"
author: ["South, Tobin","Marro, Samuele","Hardjono, Thomas","Mahari, Robert","Whitney, Cedric Deslandes","Greenwood, Dazza","Chan, Alan","Pentland, Alex"]
issued: "2025-01-16"
publisher: "arXiv"
link: "https://arxiv.org/abs/2501.09674"
doi: "10.48550/arXiv.2501.09674"
arxiv: "2501.09674"
accessed: "2026-10-13"
license: "CC BY-SA 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Agent identity, delegation and accountable gateways","Credential revocation and delegated authority for AI agents"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
---

# Authenticated Delegation and Authorized AI Agents

**Provenance.** Parallel reader read v1's credential design and risk sections; [primary HTML](https://arxiv.org/html/2501.09674v1). Found following Chan's agent-ID work. Parent wrote note; bibliographic and retraction checks pending.

**Who is behind it.** Researchers with MIT, Oxford, Harvard Law, Berkeley, GovAI and Stanford affiliations. Identity, security and law expertise; design advocacy with illustrative cases rather than deployed adoption measurements.

## Facts
- Proposed delegation tokens are "issued and signed by the human delegator" (§3.3, PDF p.7), referencing user and agent credentials. Original proposal, as of January 16, 2025. ^f1
- Proposed delegation information includes "expiration time or revocation endpoints" (§3.3, p.7). Original design, same date; implementation enforcement is not measured. ^f2

## Views
- South et al. warn centralized providers can become a "single point of surveillance" (§5.1, p.11). They also discuss scope-translation errors, repeated authentication and prompt injection. ^v1

## Summary
The paper extends familiar identity and authorization approaches with a credential for the agent and a signed record of delegation linking it to a user. Scope and lifecycle information make the resulting authorization more specific than an ordinary service login.

**Lane interpretation.** An email or tenant account can anchor a technically valid delegation without satisfying the proposed banking-KYC end state. The trust framework around the identity provider determines what the principal identifier actually means.

The distinction between natural-language intent and enforceable permissions is also central. A user request may describe an objective that a resource server cannot directly evaluate. A design needs a defined translation into allowed actions and a process for resolving ambiguous cases. The credential cannot compensate for an inaccurate policy translation.

For continuing control, useful tests would compare legitimate long-running delegation, an expired mandate, revoked authority, a stolen key and an abandoned account. Expiry and revocation improve lifecycle boundaries, but an old valid signature does not establish a human's present ability to supervise the process. This is this lane's assessment of what must be demonstrated; the paper supplies architecture and examples, not that experiment. Privacy evaluation must include issuer observations as well as what individual services learn.

## Key numbers
- Three credential roles: user, agent and delegation (§3.3).
- No independent adoption/control/evasion performance figures.

## Methods and limits
Proposal plus illustrative cases. Identity-provider semantics and resource-server enforcement remain necessary assumptions; no mandatory legal-KYC layer. Open full text wanted.

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2501.09674) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

