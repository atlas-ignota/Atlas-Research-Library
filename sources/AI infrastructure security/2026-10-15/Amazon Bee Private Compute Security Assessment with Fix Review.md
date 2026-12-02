---
type: "source"
kind: "report"
title: "Amazon Bee Private Compute: Security Assessment with Fix Review"
author: ["Dinaburg, Artem","Hess, Tjaden","Ryan, Keegan","Cygan, Artur"]
issued: "2026-09-09"
publisher: "Trail of Bits"
link: "https://raw.githubusercontent.com/trailofbits/publications/master/reviews/2026-09-amazonbeeprivatecompute-securityreview.pdf"
accessed: "2026-10-15"
tier: 1
areas: ["AI infrastructure security","AI security and control"]
topics: ["Security assessments of confidential AI serving","Remote attestation of AI inference"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# Amazon Bee Private Compute: Security Assessment with Fix Review

## Provenance

Imported from `dot escher 2026-10-15/Amazon Bee Private Compute - Audit Closure and Residual Privacy Boundaries.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

## Who is behind it

Amazon-commissioned specialist security consultants with source access; implementation evidence, bounded by client-selected scope and time.

## Facts

- Initial production clients released keys despite failed attestation; fix review reports clients "now enforce attestation" (pp.48–51,87). As of 2026-09-09; original source statement. ^c2imp20261015-19-f1

- September fix review records 17 resolved, two partial and two unresolved findings, while executive wording is "resolved or mitigated" (pp.5,84–88). As of 2026-09-09; original source statement. ^c2imp20261015-19-f2

## Views

Bee defends owner-only unscoped tokens and accepts serialization risk. Auditors identify serialization as latent, not presently exploitable (pp.77,87–88). Contextual risk acceptance, not technical closure. ^c2imp20261015-19-v1

## Summary

Trail of Bits reviewed Amazon Bee's private-compute implementation and later checked selected fixes. The sampled client-attestation finding documents a material change in enforcement: production applications were reported to enforce attestation after initially releasing keys despite failed checks. The final review still separates resolved, partially resolved and unresolved findings. Its executive statement that issues were resolved or mitigated must therefore be read alongside the detailed closure table and accepted risks. This is strong evidence about code available to a commissioned specialist team, within the engagement's scope and dates. It does not independently establish deployment across an entire fleet, certify the underlying hardware or show that every privacy property survives all future changes.

## Key numbers

- Initial production clients released keys despite failed attestation; fix review reports clients "now enforce attestation" (pp.48–51,87). As of 2026-09-09; original source statement.

- September fix review records 17 resolved, two partial and two unresolved findings, while executive wording is "resolved or mitigated" (pp.5,84–88). As of 2026-09-09; original source statement.

## Methods and limits

Eight engineer-weeks of static/dynamic review; later targeted fix checks. Nitro internals, physical attacks and most wearable security excluded; AMI testing received less time (pp.4,19,84). No fleet-wide deployment verification established here.

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above. 

## Versions and access

- https://raw.githubusercontent.com/trailofbits/publications/master/reviews/2026-09-amazonbeeprivatecompute-securityreview.pdf
