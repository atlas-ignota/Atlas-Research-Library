---
issued: "2026-04-26"
type: "source"
kind: "paper"
title: "Proof of Execution: Runtime Verification for Governed AI Agent Actions"
author: ["Rhodes, James","Kang, George"]
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.05397"
arxiv: "2607.05397"
accessed: "2026-10-19"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Automatic permission gates and task-scoped authorization"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Proof of Execution: Runtime Verification for Governed AI Agent Actions

**Provenance.** Imported from the dot draft `dot escher 2026-10-19/Proof of Execution - Prototype Checks and Deployment Assumptions.md`; two or more factual claims were checked against the original source by a reading sub-agent, and cached quotations were rechecked by the importing writer where local text was available. Inspected edition: arXiv v1 HTML; date/identifier inconsistency exists on original. The original and recovered arXiv metadata both give April 26, 2026 despite identifier 2607.05397; the unusual identifier/date relationship remains explicit. The initial prescribed bibliography lookup failed with HTTP 429/503; a serial retry later in this run succeeded.

**Who is behind it.** AlphaBitCore, Inc.; authors thank AlphaBitCore engineering team. Developers' own single-node feasibility proposal, not independent production security audit.

## Facts

- The single-node prototype latency evaluation averages 1,000 trials per measurement and reports confidence intervals; it is preliminary developer-run evidence. Exact excerpt: "Each measurement is the mean of 1,000 trials" (9 Empirical Evaluation; Table 3). As of Displayed April 2026 manuscript. Original developer-run preliminary experiment. ^f1
- The authors explicitly restrict the interpretation of injected-trace rejection tests. Exact excerpt: "These numbers confirm the mechanism, not a security property" (9 Empirical Evaluation, Detection). As of Displayed April 2026 manuscript. Original evaluation limitation. ^f2

## Views

- Rhodes and Kang explicitly say their injected-trace results confirm a mechanism rather than a security property (§9). Their preliminary prototype should be read within its assumptions. ^v1

## Summary

Proof of Execution proposes runtime verification for governed agent actions and reports single-node prototype measurements. The checked evaluation passage describes repeated latency measurements and limits what injected-trace rejection demonstrates. These are feasibility observations, rather than an independent security proof for deployment. The original page itself has inconsistent dating: the displayed April 2026 manuscript/header does not agree naturally with the 2607 arXiv identifier. The recovered arXiv bibliography also gives April 26, 2026; that agreement does not explain the unusual identifier/date relationship. The source also has an assumptions/theorem tension and differing storage-accounting descriptions; these remain reading concerns rather than independently established formal errors. No artifact was executed and no proof or deployment boundary was independently audited. The useful contribution is a concrete proposed runtime-checking approach together with unusually explicit limits on what its initial measurements establish.

## Key numbers

- The single-node prototype latency evaluation averages 1,000 trials per measurement and reports confidence intervals; it is preliminary developer-run evidence. (see [[#^f1]]).

## Methods and limits

Read original metadata, assumptions A1-A7, Theorem1, section9 and storage caption, limitations; no artifact audit or replication. Original structured HTML Table3 rows/cells checked: B0 and PoE ms columns align with all draft figures, including 4.1/6.8 and61.2/63.9. No visual screenshot check.

## Source and versions

- https://arxiv.org/html/2607.05397v1
