---
type: "source"
kind: "paper"
title: "Token-Flow Firewall: Semantic Runtime Auditing for Persistent AI Agents"
author: ["Wang, Puji","Zhang, Yingchen","Zhang, Ruqing","Guo, Jiafeng","Cheng, Xueqi"]
issued: "2026-07-09"
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.08395"
doi: "10.48550/arXiv.2607.08395"
arxiv: "2607.08395"
accessed: "2026-11-04"
license: "arXiv perpetual non-exclusive license"
tier: 2
areas: ["AI security and control"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Token-Flow Firewall: Semantic Runtime Auditing for Persistent AI Agents

**Provenance.** Imported from dot escher 2026-11-04/TokenWall - Semantic Mediation Assumes an Intact Runtime.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2607.08395v1).

**Who is behind it.** The named authors describe their own research; this is not an independent replication. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "bypass or tamper with the firewall" (2 Threat Model). Attacker prohibited from hostcompromise,log/protectedmetadata modification oroutside normalpath execution. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "rubric-based judgments (not probabilities)" (3.2 auditor outputs). Risk/uncertainty/exploitability/impact/rewrite completeness are normalized selfassessments for escalation,notcalibratedprobability. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: It does not establish an unbypassable boundary against an agent controlling that runtime or confirm downstream harm prevention from judge-labeled transfer actionability. ^v1

## Summary

TokenWall audits semantic transfers at protected source-to-sink boundaries before they are committed to memory, passed to tools or exposed externally. It combines deterministic prechecks, a local semantic auditor and stronger arbitration, allowing transfers to be passed, rewritten, deferred or blocked. The threat model trusts the host, logs and protected metadata and assumes the attacker cannot bypass or tamper with the firewall. Its normalized auditor scores are explicitly rubric judgments, not probabilities. This is evidence for a configured semantic mediation design inside an intact runtime. It does not establish an unbypassable boundary against an agent controlling that runtime or confirm downstream harm prevention from judge-labeled transfer actionability.

## Methods and limits

Structured transfers mediated in trustedruntime;noindependentTable1/2 alignment orcode checks.
