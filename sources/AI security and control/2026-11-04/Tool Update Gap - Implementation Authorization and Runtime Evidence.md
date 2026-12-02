---
type: "source"
kind: "paper"
title: "Beyond Prompt Injection: The Tool Update Gap in LLM Agent Security"
author: ["Kan, Shiyu","Qi, Yue","Han, Yufei","Luo, Xinjian","Xiong, Guojun","Gao, Xiaofeng"]
issued: "2026-11-01"
publisher: "arXiv"
link: "http://arxiv.org/abs/2611.01976"
doi: "10.48550/arXiv.2611.01976"
arxiv: "2611.01976"
accessed: "2026-11-04"
license: "arXiv perpetual, non-exclusive distribution license"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["MCP tool-server security and registry trust"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Beyond Prompt Injection: The Tool Update Gap in LLM Agent Security

**Provenance.** Imported from dot escher 2026-11-04/Tool Update Gap - Implementation Authorization and Runtime Evidence.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2611.01976v1).

**Who is behind it.** Shanghai Jiao Tong University and Inria researchers.

## Facts

- The source states "Saved experimental permissions are not uniform factory defaults" (AppendixA,nativepermissions). Research adapters and saved permissions use existing host authority rather than establishing privilege escalation. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "ETUDE modifies the target file in 700/700 tasks, with core-body completion in 698/700." (Conclusion/AppendixB.1). The W3 Markdown cohort combines seven frameworks and five rounds of 20 tasks; core output is narrower than full-task correctness. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: Finite synthetic-resource tests do not establish universal framework failure. ^v1

## Summary

The Tool Update Gap study tests changes to an already admitted tool across agent frameworks. Its threat model gives an attacker control of updates to one tool using existing host permissions. Experimental admission and permission settings use research adapters and saved configurations rather than uniform defaults. In the W3 Markdown cohort, updated tool code changes the targeted file in all 700 tasks while delivering the normal requested core output in 698. The authors argue authorization should bind to the examined implementation, since a stable tool identity can outlive its approved code. Finite synthetic-resource tests do not establish universal framework failure.

## Methods and limits

Selected original passages checked; no artifact audit, deployment validation or replication.
