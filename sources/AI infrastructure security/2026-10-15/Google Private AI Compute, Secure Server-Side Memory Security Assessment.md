---
type: "source"
kind: "report"
title: "Google Private AI Compute, Secure Server-Side Memory: Security Assessment"
author: ["Hess, Tjaden","Czarnota, Dominik","Rolling, Tyler","Berrios, Nicolás"]
issued: "2026-09-21"
publisher: "Trail of Bits"
link: "https://raw.githubusercontent.com/trailofbits/publications/master/reviews/2026-09-google-secure-memory-securityreview.pdf"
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

# Google Private AI Compute, Secure Server-Side Memory: Security Assessment

## Provenance

Imported from `dot escher 2026-10-15/Google Secure Server-Side Memory - Audit Scope and Unresolved Risks.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

## Who is behind it

Google-commissioned security specialists with source access; paid, time-boxed assessment. Google's commentary (p.8) is separate from auditor conclusions.

## Facts

- June–July review used "five engineer-weeks"; no complete PAIC, TPU or Oak review (p.4). As of 2026-09-21; original source statement. ^c2imp20261015-30-f1

- August 5–7 fix review reports "resolved eight issues" of ten; deletion rollback remains "Unresolved; risk accepted." Persistent privileged storage access and a later user session are required (pp.48–49). As of 2026-09-21; original source statement. ^c2imp20261015-30-f2

## Views

Auditors judge findings to weaken transparency and insider resistance, not enable external compromise (p.6). Weight this within reviewed scope, not as an exhaustive security guarantee. ^c2imp20261015-30-v1

## Summary

The audit concerns persistent server-side memory within Google's Private AI Compute system. Its scope includes storage key management, attestation and connections; it is not a complete review of PAIC or its TPU hardware. Four consultants supplied five engineer-weeks of work during the review window. The later fix review reports eight of ten findings resolved, with two deliberately left unresolved. This makes the document useful for distinguishing technical remediation from accepted residual risk, including restoration of deleted memories under the stated preconditions. The review provides bounded evidence about the code and architecture examined. It does not establish absence of unexamined flaws or independent verification of every deployed configuration.

## Key numbers

- June–July review used "five engineer-weeks"; no complete PAIC, TPU or Oak review (p.4). As of 2026-09-21; original source statement.

- August 5–7 fix review reports "resolved eight issues" of ten; deletion rollback remains "Unresolved; risk accepted." Persistent privileged storage access and a later user session are required (pp.48–49). As of 2026-09-21; original source statement.

## Methods and limits

Manual/AI-assisted review and static analysis; TPU/IOMMU, internal Keystore and Borg Prime excluded; deployment controls reviewed best-effort (p.11). No independent fleet validation here.

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above. 

## Versions and access

- https://raw.githubusercontent.com/trailofbits/publications/master/reviews/2026-09-google-secure-memory-securityreview.pdf
