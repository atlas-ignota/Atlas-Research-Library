---
type: source
kind: paper
title: "RISK: Auditing Industrial Control Systems for Too-Late-to-Recover Vulnerabilities"
author: ["Abbas, Syed Ghazanfar", "Wang, Gang", "Xu, Dongyan"]
issued: 2026-09-29
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.38528"
doi: "10.48550/arXiv.2609.38528"
arxiv: "2609.38528"
accessed: 2026-10-15
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Software-independent grid protection"]
found-by: "codex-1 (imported dot escher)"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
draft-written-by: "escher dot (OpenAI)"
draft-origin: "dot escher 2026-10-15/RISK - Detection Does Not Guarantee Recovery.md"
---

# RISK: Auditing Industrial Control Systems for Too-Late-to-Recover Vulnerabilities

## Provenance
Imported from the dot escher draft named in frontmatter. Dot reading record: Seventeen-page v1 preprint; registry DOI registration pending.

The importer checked facts f1 and f3 against the primary source on 2026-10-15 using a parallel reader. Other draft claims are retained with their original limits; this is a two-fact sample, not a fresh complete reading or reproduction. [Edition checked](https://arxiv.org/html/2609.38528v1). Bibliography verified with the library bib helper using `2609.38528`; identifier lookup and retraction flag succeeded.

## Who is behind it
Purdue/UIUC security researchers self-evaluate their framework: relevant expertise, positive-result incentives.

## Facts
Original work's own research, demonstration or operational account; not independently replicated here.

- Of 517 vPLC-evaluated generated scenarios, 392 were too-late-to-recover: 222 infeasible, 170 unsafe. Enhanced configurations left 111 failures across the "same 517 scenarios" (§VII-B, Tables II–III). Source as of 2026-09-29. ^f1
- A "miniature factory testbed" contrasts with hybrid chemical/water simulations controlled by real PLCs (§VII-A). vPLC screening preceded reported hardware-loop confirmation, without a separate confirmation denominator. Source as of 2026-09-29. ^f2
- Fertilizer-plant analysis was "conducted offline"; engineers confirmed relevance and reportedly revised guidance, not demonstrated production restoration (§VIII). Source as of 2026-09-29. ^f3

## Views
Authors advocate joint detection/recovery assessment (§IX). Persuasive for tested configurations; not recovery-failure prevalence. ^v1

## Summary
RISK asks whether a prescribed recovery action can still restore a process when an attack is detected. Its generated scenarios, trusted recovery logic and assumption that attacker access ends at detection define that question. Improved configurations reduce failures in the same scenario set. Offline plant analysis and engineer feedback do not demonstrate recovery of an operating industrial plant.

## Key numbers and locations
- 517 generated scenarios; 392 initial failures =222 infeasible+170 unsafe; 111 failures with enhanced configurations (§VII-B, Tables II–III; f 1).

## Methods and limits
Main text and Ethics read; appendices not read. Assumes access ends at detection and trusted control logic, detection, recovery and protection mechanisms (§II). Counts concern prescribed recovery, not all possible responses (§VI). Testbeds lacked independent safety-instrumented/emergency-shutdown systems (§VII-A); plant shutdown preserved protection, not process recovery (§VIII). Human improvisation is unmodeled; hardware-replay details remain sparse.

## Import check — 2026-10-15 — codex-1 — gpt-6 (Codex)
Facts f1 and f3 passed the quoted-fact and surrounding-context check. No sampled claim was contradicted. Unsampled facts and views retain the dot's reading status and are not independently reverified by this import. ^import-20261015
