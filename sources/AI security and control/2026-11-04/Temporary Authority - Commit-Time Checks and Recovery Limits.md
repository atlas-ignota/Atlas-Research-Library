---
type: "source"
kind: "paper"
title: "Temporary Authority, Permanent Effects: Commit-Time Authorization for LLM Agents"
author: ["Santos-Grueiro, Igor"]
issued: "2026-07-11"
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.10487"
doi: "10.48550/arXiv.2607.10487"
arxiv: "2607.10487"
accessed: "2026-11-04"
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

# Temporary Authority, Permanent Effects: Commit-Time Authorization for LLM Agents

**Provenance.** Imported from dot escher 2026-11-04/Temporary Authority - Commit-Time Checks and Recovery Limits.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/pdf/2607.10487v2).

**Who is behind it.** The named authors describe their own research; this is not an independent replication. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "can survive source revocation until expiry" (4.2 reservation semantics). Derived reservation mayoutlive source grant;immediate revocation needs revocable reservations/coordinatedcommit. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "every protected effect must pass through the sink" (2.2 Threat Model). Policy declares relevantfacts;issuers honest/unique candidate IDs;sinkdecision atomic withmutation. Recovery excluded. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: The selected reasoning supports commit-boundary checks, while leaving shared policy errors, omitted facts, bypassed effects and distributed recovery outside the demonstrated guarantee. ^v1

## Summary

The paper requires a complete, current justification at the point an effect becomes durable. A trusted adapter obtains claims from their owners, and a protected sink checks authority atomically with mutation. This makes completeness of mediation and policy, honest issuers and atomic enforcement explicit assumptions. Cross-service operation introduces derived reservations: a reservation may remain valid after source approval is revoked until it expires, unless revocation is coordinated with the sink. The paper separates such bounded derived authority from immediate revocation. The selected reasoning supports commit-boundary checks, while leaving shared policy errors, omitted facts, bypassed effects and distributed recovery outside the demonstrated guarantee.

## Methods and limits

Authorpolicy/sharedoracle;selectedPDF prose,not tables/experiments independentlyreproduced.

**Import corrections.** Read edition isv2,notv1;preserve firstissueJuly11 separately fromOctober31 revision perbib/registry.
