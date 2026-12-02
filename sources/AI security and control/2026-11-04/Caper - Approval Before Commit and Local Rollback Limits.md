---
type: "source"
kind: "paper"
title: "\"Shall We Approve?\" Consequence-Aware Approval for Autonomous Coding Agents"
author: ["Wu, Weiheng","Chen, Junkai","Sun, Zhensu","Shi, Jieke","Lyu, Yunbo","Lo, David"]
issued: "2026-10-29"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.40753"
doi: "10.48550/arXiv.2610.40753"
arxiv: "2610.40753"
accessed: "2026-11-04"
license: "CC BY 4.0"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["Automatic permission gates and task-scoped authorization"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# "Shall We Approve?" Consequence-Aware Approval for Autonomous Coding Agents

**Provenance.** Imported from dot escher 2026-11-04/Caper - Approval Before Commit and Local Rollback Limits.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2610.40753v1).

**Who is behind it.** Singapore Management University researchers.

## Facts

- The source states "pre-executed in a snapshotted sandbox" (1 Introduction, Contributions). Executes once under tracing, keeps allowed state and returns output; blocks roll back snapshot. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "same actor, read before consequence" (4.2 effects attribution). Attribution is actor/time association, not proof of data flow. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: No unrestricted-network containment guarantee follows. ^v1

## Summary

Caper pre-executes a shell command once in a snapshotted container and withholds the result while a separate approver assesses its observed effects. Allowed state remains; blocked state is rolled back. Its compact effects report links reads and later consequences by process actor and ordering, not by proving a data-flow relationship. The limitations emphasize that rollback restores only the container filesystem: network calls, remote writes or started processes may already have effects that cannot be undone. Deployment must therefore isolate the pre-execution environment. This design helps distinguish consequence observation from approval and commitment, but leaves isolation, report coverage and the approver as trusted components. No unrestricted-network containment guarantee follows.

## Methods and limits

Limitations explicitly say rollback restores only container filesystem; external effects before approval cannot be undone. Table outcomes not independently aligned.
