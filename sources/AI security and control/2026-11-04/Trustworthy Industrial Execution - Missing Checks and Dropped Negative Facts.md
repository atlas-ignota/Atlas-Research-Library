---
type: "source"
kind: "paper"
title: "Trustworthy Execution of Industrial Agents"
author: ["Wang, Zhongjie","Liu, Mingyi","He, Xiang","Wang, Xiao","Yu, Shuang","Wang, Kai"]
issued: "2026-11-01"
publisher: "arXiv"
link: "http://arxiv.org/abs/2611.02300"
doi: "10.48550/arXiv.2611.02300"
arxiv: "2611.02300"
accessed: "2026-11-04"
tier: 2
areas: ["AI security and control"]
topics: ["AI control and programming of industrial systems"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Trustworthy Execution of Industrial Agents

**Provenance.** Imported from dot escher 2026-11-04/Trustworthy Industrial Execution - Missing Checks and Dropped Negative Facts.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2611.02300v1).

**Who is behind it.** The named authors describe their own research; this is not an independent replication. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "returns MATCH, ALLOWED, and COMMITTED with a changed test baseline." (§11.7.3,V4-017). Twelve channels were 2.4 mm wide against a 1.6 mm requirement; width was unchecked. Adding it blocks activation, while a diameter check remains missing. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "The expected label and implementation thus agree while both are wrong about the new artifact." (§11.7.3,V4-028). Nested/flat field disagreement dropped a negative fact. Repair rejects the invalid artifact and holds missing status; these are permission rechecks, not activation readbacks. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: These cases show why label agreement is not independent correctness or complete contract coverage. ^v1

## Summary

This industrial-agent framework distinguishes observed tool effects, checking and current permission, but its own challenges reveal coverage and interface failures. One cold-plate case commits a changed test baseline with 2.4 mm channels despite a 1.6 mm requirement because width was not checked. Adding that predicate blocks the case, while another mandatory diameter check remains absent. A recovery case records a negative interface fact in a nested field that the consumer misses; an incorrect expected label then agrees with the erroneous permission. Repair corrects field handling and holds missing status. These cases show why label agreement is not independent correctness or complete contract coverage.

## Methods and limits

Selected original passages checked; no artifact audit, deployment validation or replication.
