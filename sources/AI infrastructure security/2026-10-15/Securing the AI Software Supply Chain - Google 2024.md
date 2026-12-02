---
type: source
kind: report
title: "Securing the AI Software Supply Chain"
author: ["Chaudhuri, Shamik", "Dasgupta, Kingshuk", "Hepworth, Isaac", "Le, Michael", "Lodato, Mark", "Maruseac, Mihai", "Meiklejohn, Sarah", "Minkus, Tehila", "Olive, Kara"]
issued: 2024-04
publisher: "Google"
link: "https://research.google/pubs/securing-the-ai-software-supply-chain/"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Auditing model-weight custody and retirement","Model-weight copies, hosting custody and inventory completeness"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Securing the AI Software Supply Chain

**Provenance.** Google SAIF white paper, an unread lead from the prior custody run. Read the [official PDF](https://storage.googleapis.com/gweb-research2023-media/pubtools/7769.pdf), especially pp.6, 33–42 and 45–50. Parent inspected the source text after a delegated reader's summary. Bibliography is from the PDF byline and cover; no DOI/arXiv ID established.

**Who is behind it.** Google security/supply-chain practitioners describing the company's own engineering and recommending industry adoption of related tools. Individual roles/funding were not verified. This is a vendor's technical account, not an independent audit of its inventory.

## Facts

- The paper expressly leaves "confidentiality, privacy" outside scope (p.6, note 1). As of April 2024; original scope declaration. ^f1
- Google describes catalog entries associated with an asset stored in "one or many locations" and globally unique dataset/model-version IDs linked to downstream jobs (p.40). As of April 2024; company implementation claim. ^f2
- Listed model metadata include "Location", "Owner" and "SHA-256 Hash", alongside identifiers, dates, format and size (p.41). As of April 2024; original metadata specification, not a published inventory export. ^f3
- Explicit provenance logging faces the problem of covering "all the ways" models/data are read or written; infrastructure logs are harder to relate accurately to artifacts (p.42). As of April 2024; original engineering limitation. ^f4

## Views

- Google recommends an "accurate inventory" of all models used or produced to respond to vulnerabilities (p.35). Reasoning: inputs change through training iterations, so vulnerability response needs dependency and artifact traceability. No completeness confidence or audit result is given. ^v1
- Google argues for tamper-evident provenance, signing and extending BAB/SLSA rather than inventing a wholly separate supply-chain system (pp.36–39, 49–50). Its model-signing adoption was still in progress in this edition. ^v2

## Summary

The engineering design distinguishes model identity from the physical places holding an asset. Globally unique version IDs, recorded locations, ownership and hashes allow downstream jobs to be traced to a specific input snapshot. That is a useful foundation for identifying affected artifacts after an incident.

The white paper's objective is integrity and provenance. It explains how authorized production artifacts and their dependencies can be signed, cataloged and checked. These mechanisms can show where an approved artifact came from and whether it changed. They do not, by themselves, demonstrate that an undeclared copy does not exist or that all obsolete copies were erased.

The paper is unusually candid about collection coverage. Recording lineage in libraries misses activity outside the instrumented read/write paths; mining infrastructure logs makes artifact relationships difficult to reconstruct; a restrictive execution sandbox would require organizational adoption across workflows. These limitations matter when evaluating whether a model registry is a complete inventory. No auditor's independently challenged inventory, model-copy count or deletion test is published in this report.

## Key numbers

- SHA-256 is a listed artifact metadata field (p.41), an identity/integrity mechanism rather than a copy count.
- The paper gives no measured inventory recall or destruction coverage.

## Methods and limits

Architecture description and recommendations, not an experiment or assurance opinion. Some ideas are described as exploration or ongoing adoption in 2024. Do not project those statements into confirmed deployment in 2026. Read sections concern production provenance and asset cataloging; this is not evidence that every backup, cache or partner copy is reconciled.
