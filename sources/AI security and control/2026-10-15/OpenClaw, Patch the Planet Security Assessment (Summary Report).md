---
type: "source"
kind: "report"
title: "OpenClaw, Patch the Planet: Security Assessment (Summary Report)"
author: ["Judson, Samuel","Bourtoule, Lucas","Trail of Bits"]
issued: "2026-09-15"
publisher: "Trail of Bits"
link: "https://raw.githubusercontent.com/trailofbits/publications/master/reviews/2026-09-openai-openclaw-securityreview.pdf"
accessed: "2026-10-15"
license: "All rights reserved; reproduction/distribution requires written permission."
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["Automatic permission gates and task-scoped authorization"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# OpenClaw, Patch the Planet: Security Assessment (Summary Report)

## Provenance

Imported from `dot escher 2026-10-15/OpenClaw - Requester Revocation and Child-Session Control Boundaries.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

## Who is behind it

Trail of Bits consultants Judson/Bourtoule; OpenAI commissioned this assessment using its preview model. Specialist but commissioned, time-boxed assessment.

## Facts

- Target: "v2026.8.1-beta.2" (p.3); three engineer-weeks (p.4). As of 2026-09-15; original source statement. ^c2imp20261015-53-f1

- "212" granular findings yielded 27 advisory submissions, one architectural submission and three hardening submissions; 189 findings were consolidated outside the clarified threat model (pp.4,7–8). Not 212 unique surviving vulnerabilities. As of 2026-09-15; original source statement. ^c2imp20261015-53-f2

## Views

Trail of Bits interprets the model as requiring trusted inputs and recommends origin-bound delegation; maintainer clarifications exclude same-Gateway session isolation from supported security boundaries (pp.4–5,7). Weight as scoped expert analysis, not production-insecurity proof. ^c2imp20261015-53-v1

## Summary

The summary report concerns a pinned OpenClaw beta revision and a bounded security engagement. Its granular finding count is consolidated into disclosure units, including variants of common boundary failures and findings outside the clarified threat model. It should not be read as a count of unique unresolved vulnerabilities in every current deployment. Requester-scoped denial, revocation and child-session cancellation remain separate enforcement questions.

## Key numbers

- Target: "v2026.8.1-beta.2" (p.3); three engineer-weeks (p.4). As of 2026-09-15; original source statement.

- "212" granular findings yielded 27 advisory submissions, one architectural submission and three hardening submissions; 189 findings were consolidated outside the clarified threat model (pp.4,7–8). Not 212 unique surviving vulnerabilities. As of 2026-09-15; original source statement.

## Methods and limits

Static/dynamic, AI-driven review (p.4); summary titles do not establish present-day remediation or reproduce underlying tests.

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above. 

## Versions and access

- https://raw.githubusercontent.com/trailofbits/publications/master/reviews/2026-09-openai-openclaw-securityreview.pdf
