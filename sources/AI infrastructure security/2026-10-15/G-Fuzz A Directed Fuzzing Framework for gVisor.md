---
type: "source"
kind: "paper"
title: "G-Fuzz: A Directed Fuzzing Framework for gVisor"
author: ["Li, Yuwei","Chen, Yuan","Ji, Shouling","Zhang, Xuhong","Yan, Guanglu","Liu, Alex X.","Wu, Chunming","Pan, Zulie","Lin, Peng"]
issued: "2024-09-20"
publisher: "arXiv"
link: "http://arxiv.org/abs/2409.13139"
doi: "10.1109/TDSC.2023.3244825"
arxiv: "2409.13139"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Testing AI-agent sandboxes and host integration boundaries"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# G-Fuzz: A Directed Fuzzing Framework for gVisor

## Provenance

Imported from `dot escher 2026-10-15/G-Fuzz - Customized gVisor Testing and Repair Evidence Limits.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

## Who is behind it

University and Ant Group researchers built and evaluated G-Fuzz; relevant kernel expertise, developer/deployment interests.

## Facts

- Main comparison: "20 repetitions" against Syzkaller and author-built Syz-Go. Any fuzzer reached 26/50 general targets and 22/50 patch targets within 24 hours; 11/30 selected known bugs within 72 hours (§V). As of 2024-09-20; original source statement. ^c2imp20261015-33-f1

- Ant Group deployment targeted upstream-vulnerable code present in customized gVisor-x. Authors report "seven new vulnerabilities in gVisor-x," confirmed by its developers; only partial details disclosed (§VI-D, Table XII). As of 2024-09-20; original source statement. ^c2imp20261015-33-f2

## Views

Authors judge G-Fuzz more efficient and stable (§IX). Weight as comparative, author-run testing, not independent operational assurance. ^c2imp20261015-33-v1

## Summary

G-Fuzz's main comparisons use repeated, time-bounded fuzzing runs. Its industrial result concerns vulnerabilities found in Ant Group's customized gVisor-x after checking whether upstream-vulnerable code was present. Developer confirmation and partial disclosure strengthen the finding beyond a simulated alarm, but do not establish public repair coverage or deployment of fixes. The source should inform discovery and triage mechanisms separately from claims about complete sandbox assurance.

## Key numbers

- Main comparison: "20 repetitions" against Syzkaller and author-built Syz-Go. Any fuzzer reached 26/50 general targets and 22/50 patch targets within 24 hours; 11/30 selected known bugs within 72 hours (§V). As of 2024-09-20; original source statement.

## Methods and limits

Failed runs count at timeout in mean time-to-exposure; entirely unreached targets are omitted from displayed comparison tables (§V-A–D). Known bugs were prevalidated using existing reproductions, withheld during fuzzing (§V-D). Patch-code reachability is not repair verification. No independent remediation retest or demonstrated sandbox escape is reported. Expertise-dependent inference and bounded targets/time constrain generalization (§VII).

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above. 

## Versions and access

- https://arxiv.org/html/2409.13139v1
