---
type: "source"
kind: "paper"
title: "From Capability to Assurance in Autonomous Penetration-Testing Harnesses: A Framework and Reference Implementation"
author: ["Barbosa, Joas Antonio dos Santos"]
issued: "2026-09-19"
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.22664"
doi: "10.48550/arXiv.2609.22664"
arxiv: "2609.22664"
accessed: "2026-11-04"
license: "CC BY 4.0"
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

# From Capability to Assurance in Autonomous Penetration-Testing Harnesses: A Framework and Reference Implementation

**Provenance.** Imported from dot escher 2026-11-04/NeuroSploit - Authorization Entry Gap and Unanchored Audit Limits.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2609.22664v1).

**Who is behind it.** The named authors describe their own research; this is not an independent replication. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "the offline engagement still reconned it and logged engagement-start as allow" (§V-D). The tested build does not refuse an out-of-grant primary target at engagement start. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "external anchoring against a full-rewrite adversary remains design-only." (§V-D). Executed tests cover local alteration, removal and reordering, not the full tampering battery or whole-chain replacement. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: Broader adversarial/multi-target evaluation remains future work. ^v1

## Summary

The author evaluates a pinned NeuroSploit harness against proposed grounding, authorization and audit properties. Its token checks constrain discovered targets, but the tested offline engagement still reconnoiters an out-of-grant primary target and logs the start as allowed. Hash-chained logs detect tested local alterations, removals and reorderings, while external anchoring against replacement of the whole chain remains design-only. The shared-secret authorization scheme establishes key possession rather than separate client intent. These gaps show why successful component tests and valid tokens do not demonstrate end-to-end authorization or independently anchored history. Broader adversarial/multi-target evaluation remains future work.

## Methods and limits

Selected primary passages checked, no independent event validation or replication.
