---
type: source
kind: webpage
title: "Cabinet Office: Assist"
author: ["Cabinet Office"]
issued: 2025-06-04
publisher: "GOV.UK"
link: "https://www.gov.uk/algorithmic-transparency-records/cabinet-office-assist"
accessed: 2026-10-16
license: "Open Government Licence v3.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["AI adoption in government"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Cabinet Office: Assist

## Provenance

Original operator-supplied Algorithmic Transparency Recording Standard (ATRS) record. Allied reader read the full record; parent checked relevant fetched sections. First published 2025-06-04; updated 2026-07-30. Model and scale statements refer to July 2026, not first publication.

## Who is behind it

Cabinet Office Government Communications owns the service. This is a first-party description of architecture, use and mitigations, not an independent assurance test. Procurement/development suppliers are separate from model provider Anthropic and host AWS.

## Facts

- The service phase is "Production" (§4.1.2). Its model field says "Claude Sonnet 5 (July 2026)" and some background tasks use Haiku 4.5 (§§4.1.4, 4.2.2). As of July 2026; original operator record. ^f1

- Assist is "currently accessible to c. 8,500 members (July 2026)" of the government communications profession (§3.3). Original operator access count, not active use or a number of departments sharing one model. ^f2

- "Assist is not designed for automated decision-making" (§2.2); users are responsible for onward use (§3.1). Outputs are text and RAG citations (§3.2). As of the July 2026 record; original scope and responsibility statements. ^f3

- Model access is through AWS Bedrock; the operator says "All data processing stays within AWS." (§2.1). Users must complete onboarding and AI-for-Communicators training; training includes output accuracy/bias checking (§§3.5, 5.2). As of the record; original operator assertions, not demonstrated compliance or an independently functioning fallback. ^f4

## Views

- The operator argues communications-specific prompts, retrieval and training improve useful output. It reports perceived benefits but no test of a malicious model, correlated model error or loss of the shared platform. ^v1

## Summary

Assist is an unusually specific public deployment record: it names a production service, current main and background models, serving route, eligible population and a restricted decision role. The same system is available across the communications profession, but the record does not disclose active usage or model-specific organizational concentration.

The application’s permissions should be distinguished from general capabilities of its base model. The record links a model system card mentioning agentic tasks and computer use, while Assist itself returns text, optionally retrieves communications guidance and searches GOV.UK. Its stated role is assistance to human communicators, with responsibility and checking left to users. Training and penetration testing are described; a separate verification model, independent manual continuity process or measured fallback exercise is not.

## Key numbers

- Approximately 8,500 eligible members, July 2026 (§3.3).
- Claude Sonnet 5 main model, Haiku 4.5 background tasks (§§4.1.4, 4.2.2).

## Methods and limits

- Operator self-description; access does not establish regular use.
- No per-department shares, external action privileges or operationally tested independent fallback.
