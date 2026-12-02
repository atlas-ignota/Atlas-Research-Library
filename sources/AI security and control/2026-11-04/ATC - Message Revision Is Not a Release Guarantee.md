---
type: "source"
kind: "paper"
title: "ATC: Agent Trajectory Control for Role-Contract Enforcement in Black-Box Multi-Agent Systems"
author: ["Maliha, Maisha","Pramanik, Vishal","Jha, Sumit Kumar"]
issued: "2026-11-03"
publisher: "arXiv"
link: "http://arxiv.org/abs/2611.04321"
doi: "10.48550/arXiv.2611.04321"
arxiv: "2611.04321"
accessed: "2026-11-04"
license: "CC BY 4.0"
tier: 2
areas: ["AI security and control"]
topics: ["Reliability of multi-agent AI teams"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# ATC: Agent Trajectory Control for Role-Contract Enforcement in Black-Box Multi-Agent Systems

**Provenance.** Imported from dot escher 2026-11-04/ATC - Message Revision Is Not a Release Guarantee.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2611.04321v1).

**Who is behind it.** The named authors describe their own research; this is not an independent replication. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "revised message is re-evaluated before release" (§3, message-boundary controller description). Proposes encode, score, correct, regenerate and reevaluate trajectory; description alone does not establish guaranteed pass gate. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "This guarantee is intentionally local." (Appendix A1.4). Guarantee applies to continuous behavior vector before regeneration; text says drift must be measured on released output rather than assumed to decrease. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: The selected passages establish a revision procedure and its stated proof boundary; they do not independently establish that every released message passes a contract, that judging is complete or that external effects are prevented. ^v1

## Summary

ATC controls proposed multi-agent messages through encoding, scoring, correction, regeneration and reevaluation before release. Its correction argument is explicitly local to a continuous behavior vector before text regeneration. The authors say released text must be reencoded and measured again instead of assuming that the proof carries through generation. This is an important separation between a mathematically constrained internal correction and verified behavior of the actual output. The selected passages establish a revision procedure and its stated proof boundary; they do not independently establish that every released message passes a contract, that judging is complete or that external effects are prevented.

## Methods and limits

Read methods and Appendix A1.4; numeric Table2 and Algorithm1 release logic not independently verified in this check. Do not promote retained numerical draft claims as newly checked.
