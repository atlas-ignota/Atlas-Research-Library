---
type: "source"
kind: "report"
title: "PyTorch ExecuTorch: Security Assessment"
author: ["Cygan, Artur","Vandevanter, Will","Dahlgren, Fredrik"]
issued: "2026-06-25"
publisher: "Trail of Bits"
link: "https://raw.githubusercontent.com/trailofbits/publications/master/reviews/2026-06-pytorch-executorch-securityreview.pdf"
accessed: "2026-10-15"
tier: 1
areas: ["AI infrastructure security","AI security and control"]
topics: ["Model artifact signing and loading integrity"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# PyTorch ExecuTorch: Security Assessment

## Provenance

Imported from `dot escher 2026-10-15/PyTorch ExecuTorch - Security Assessment and Fix-Review Boundaries.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

## Who is behind it

OSTIF commissioned Trail of Bits security specialists; direct code access and retesting, but time-boxed commercial review.

## Facts

- January–February review used static/manual analysis and fuzzing, totaling "nine engineer-weeks" (p.4). Target commit: 7793b1d6601ae793a8a7246d24c7c56c93bd0c48 (p.9). As of 2026-06-25; original source statement. ^c2imp20261015-85-f1

- Forty-two findings included eight high-severity and 32 categorized "Data Validation" (p.7). These are audit findings, not production incidents. As of 2026-06-25; original source statement. ^c2imp20261015-85-f2

## Views

Auditors advise against untrusted-model loading (p.5); strong evidence for the reviewed versions, not a current-version verdict. ^c2imp20261015-85-v1

## Summary

Trail of Bits reviewed a pinned ExecuTorch revision with manual and automated techniques, including fuzzing. The report identifies a broad pattern of insufficient validation when handling model files, with data-validation findings making up most of the audit's total. The risk is tied to processing attacker-controlled inputs with the affected runtime and backend components. These are audit findings, not a count of observed production compromises. Later fix-review outcomes need to be read separately from the discovery count, including partial resolutions and unresolved design choices. The engagement provides concrete evidence about reviewable code and repair status, while deployment of corrected versions and security of unexamined components remain outside what the sampled passages establish.

## Key numbers

- January–February review used static/manual analysis and fuzzing, totaling "nine engineer-weeks" (p.4). Target commit: 7793b1d6601ae793a8a7246d24c7c56c93bd0c48 (p.9). As of 2026-06-25; original source statement.

- Forty-two findings included eight high-severity and 32 categorized "Data Validation" (p.7). These are audit findings, not production incidents. As of 2026-06-25; original source statement.

## Methods and limits

Python export, multiple backends, and mobile integrations lack comprehensive coverage (pp.10–11). Fix verification is not model-safety or hardware certification.

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above. 

## Versions and access

- https://raw.githubusercontent.com/trailofbits/publications/master/reviews/2026-06-pytorch-executorch-securityreview.pdf
