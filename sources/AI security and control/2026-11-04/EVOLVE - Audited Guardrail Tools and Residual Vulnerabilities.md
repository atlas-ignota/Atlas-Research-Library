---
type: "source"
kind: "paper"
title: "Cumulative and Audited Guardrail Tool Evolution for LLM Agent Safety"
author: ["Yang, Xiao","Liu, Aishan","Liang, Siyuan","Ying, Zonghao","Wang, Le","Wang, Jiakai","Liu, Xianglong","Tao, Dacheng"]
issued: "2026-11-02"
publisher: "arXiv"
link: "http://arxiv.org/abs/2611.02516"
doi: "10.48550/arXiv.2611.02516"
arxiv: "2611.02516"
accessed: "2026-11-04"
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["Validation and calibration of automated judges"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Cumulative and Audited Guardrail Tool Evolution for LLM Agent Safety

**Provenance.** Imported from dot escher 2026-11-04/EVOLVE - Audited Guardrail Tools and Residual Vulnerabilities.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2611.02516v1).

**Who is behind it.** The named authors describe their own research; this is not an independent replication. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "at most three rounds; tools that still fail are discarded" (§3.8). Passing audit gates admission to lifelong tool library; not proof tool is correct. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "another 120 audited tools from the post-repair stage" (Appendix8, Human Reviewer Validation). For each benchmark120 pre-audit and another120 post-repair tools sampled;4 nondeveloper security researchers blind to LLM verdict, same10 CWE categories. Not a demonstrated paired sample. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: It does not establish non-bypassable enforcement or elimination of defects beyond the inspected CWE categories. ^v1

## Summary

EVOLVE builds reusable guardrail tools and audits code before admission to its accumulated library. Failed candidates may be optimized and rechecked for at most three rounds; persistent failures are discarded. The human-validation design separately samples one hundred twenty tools before audit and another one hundred twenty after repair for each benchmark, with reviewers blind to model judgments. That design can compare sampled vulnerability prevalence and agreement, but does not itself show that each particular vulnerable tool was repaired. Admission means the chosen audit accepted the code. It does not establish non-bypassable enforcement or elimination of defects beyond the inspected CWE categories.

## Methods and limits

Read admission procedure and human-review prose; Table3 numeric vulnerable counts not visually checked, no code or replication.
