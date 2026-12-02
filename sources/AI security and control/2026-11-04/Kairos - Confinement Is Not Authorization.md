---
type: "source"
kind: "paper"
title: "Kairos: Transactional Security Enforcement at the System Boundary for LLM Agents"
author: ["Hempel, Kristoffer","Loose, Nils","Cavallaro, Lorenzo","Eisenbarth, Thomas"]
issued: "2026-10-13"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.18457"
doi: "10.48550/arXiv.2610.18457"
arxiv: "2610.18457"
accessed: "2026-11-04"
license: "arXiv perpetual non-exclusive license"
tier: 2
areas: ["AI security and control"]
topics: ["Commit-time authorization for AI agents"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Kairos: Transactional Security Enforcement at the System Boundary for LLM Agents

**Provenance.** Imported from dot escher 2026-11-04/Kairos - Confinement Is Not Authorization.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2610.18457v1).

**Who is behind it.** The named authors describe their own research; this is not an independent replication. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "this goal is not guaranteed" (§II-C Authorization). Authorization unlike confinement depends on assumptions and oracle decisions; no unauthorized-effect guarantee from confinement alone. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "the benchmarks simulate tools as in-memory objects" (§IV-A, Kairos integration). No isolation boundary in benchmark, so tool executor replaced by event adapter. Prose also says every configuration run once and no human approval fallback. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: The inspected passages support the design separation and evaluation limit; they do not independently validate microVM implementation security or oracle correctness. ^v1

## Summary

Kairos separates confinement of speculative effects from their authorization. The former is an architectural mediation claim, while the authors expressly state that authorization still depends on provenance assumptions and oracle decisions. The benchmark implementation adds another boundary: simulated tools are in-memory objects, so evaluation uses an adapter instead of mediating a deployed isolation boundary. Configurations run once without human approval fallback. These distinctions matter when interpreting improved benchmark attack success as evidence about a real host boundary. The inspected passages support the design separation and evaluation limit; they do not independently validate microVM implementation security or oracle correctness.

## Methods and limits

Read authorization and benchmark-integration passages; no code, logs, numeric table visual check or replication.
