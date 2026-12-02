---
type: "source"
kind: "paper"
title: "Provisional Reachability: Containing Agents by Making Every Crossing Revocable"
author: ["Takashita, Yoshiaki"]
issued: "2026-09-18"
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.21957"
doi: "10.48550/arXiv.2609.21957"
arxiv: "2609.21957"
accessed: "2026-11-04"
license: "arXiv perpetual, non-exclusive distribution license"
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

# Provisional Reachability: Containing Agents by Making Every Crossing Revocable

**Provenance.** Imported from dot escher 2026-11-04/Provisional Reachability - Containing Agents by Making Every Crossing Revocable.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2609.21957v1).

**Who is behind it.** The named authors describe their own research; this is not an independent replication. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "audits are independent and uniform over held items" (14 limitations). Changing sampling according to item properties lets adversary learn; bound no longer follows. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "including items marked but not yet judged" (13 failure history). Original implementation released unresolved audited items; author says fixed after contract test missed distinction between marking and blocking. Only shell release implemented. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: Expected leakage bounds, working release machinery and usable service therefore require separate evidence. ^v1

## Summary

The proposal seeks to contain agents by holding side effects in windows, sampling audits and retaining the ability to revoke outcomes. The mathematical sampling claim depends on independent uniform audits, reliable recognition and genuinely revocable releases. The author's implementation history shows why those assumptions must be checked operationally: an early version marked audited items but released them before judgments were resolved, and the contract test did not catch that gap. The reported fix prevents unresolved release; only shell commands have a release implementation. The system has not faced adversarial deployment, and rotation remains simulated. Expected leakage bounds, working release machinery and usable service therefore require separate evidence.

## Methods and limits

One-environment contract testing, explicitly not adversarial deployment; simulations do not establish live receiver channel capacities.
