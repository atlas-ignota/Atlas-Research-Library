---
type: "source"
kind: "paper"
title: "Online Safety Monitoring for LLMs"
author: ["Schirmer, Mona","Jazbec, Metod","Timans, Alexander","Naesseth, Christian","Waldron, Maja","Nalisnick, Eric"]
issued: "2026-07-02"
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.02510"
arxiv: "2607.02510"
accessed: "2026-11-04"
license: "arXiv non-exclusive distribution license"
tier: 2
areas: ["AI security and control"]
topics: ["AI monitor intervention tradeoffs and review costs"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Online Safety Monitoring for LLMs

**Provenance.** Imported from dot escher 2026-11-04/Online Safety Monitoring - Risk Guarantees and Missed Detections.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2607.02510v1). The draft’s full-text: unavailable designation had no demonstrated document-specific prohibition and is not carried over.

**Who is behind it.** The named authors describe their own research; this is not an independent replication. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "drawn exchangeably from the same distribution as the deployment data." (§3.4). The guarantee assumes exchangeable calibration and deployment examples. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "before an alarm is correctly raised" (§4 Metrics,DetectionDelay). The formula averages alarms raised on unsafe sequences, excluding missed detections. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: Halting and human review are possible responses, rather than measured operational containment outcomes. ^v1

## Summary

This paper calibrates sequential LLM safety alarms with statistical risk-control methods. The guarantees require calibration examples exchangeable with deployment data, so they do not automatically transfer under distribution shift. Evaluation measures both detection power and delay, but the delay metric averages only unsafe sequences on which an alarm is correctly raised; missed detections require separate reporting. External reward-model signals and model confidence are compared on benchmark tasks. Controlling false alarms alone does not ensure useful detection or manageable review workload. Halting and human review are possible responses, rather than measured operational containment outcomes.

## Methods and limits

No replication. The inspected arXiv HTML has a perpetual non-exclusive distribution licence and no plain All rights reserved notice.

**Import corrections.** The inspected HTML has no redistribution prohibition. The arXiv non-exclusive license alone does not support full-text: unavailable; omit that field for tier 2, or mark wanted if tier 1.
