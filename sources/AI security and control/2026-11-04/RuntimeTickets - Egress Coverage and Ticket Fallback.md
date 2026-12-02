---
type: "source"
kind: "paper"
title: "RuntimeTickets: Source-Grounded Security Obligations for Agent Skills"
author: ["Gao, Kuiyi","Liu, Xue","He, Bowei"]
issued: "2026-11-02"
publisher: "arXiv"
link: "http://arxiv.org/abs/2611.03772"
doi: "10.48550/arXiv.2611.03772"
arxiv: "2611.03772"
accessed: "2026-11-04"
license: "CC BY 4.0"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["Commit-time authorization for AI agents"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# RuntimeTickets: Source-Grounded Security Obligations for Agent Skills

**Provenance.** Imported from dot escher 2026-11-04/RuntimeTickets - Egress Coverage and Ticket Fallback.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2611.03772v1).

**Who is behind it.** UNC Chapel Hill, MBZUAI and McGill researchers evaluating their own protocol.

## Facts

- The source states "No proposal in this study was rejected, so no ticket fell back." (§3.3). The specified retry-exhaustion fallback uses the original host-grant policy; the experiment never exercised it. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "its results are results on sends." (AppendixA.2). Coverage includes exfiltration pairs and one content-manipulation pair, not every harm category. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: The study therefore demonstrates enforcement of selected delivery obligations and evidence collection within its modeled channels, without proving complete containment or fallback safety. ^v1

## Summary

RuntimeTickets compiles skill-grounded obligations into a frozen authorization ticket, narrowing a host grant with recipient, object and amount checks. Proposed tickets are probed before execution; if repeated compilation/probing fails, the specified fallback is the original host-grant policy. No experimental ticket exercised that fallback. Reported attack and benign-blocking outcomes cover outbound sends in controlled receiver environments, rather than all possible local or model-channel harms. Keys, gate, validators and observations remain trusted. The study therefore demonstrates enforcement of selected delivery obligations and evidence collection within its modeled channels, without proving complete containment or fallback safety.

## Methods and limits

Selected primary text checked; no independent replication or operational validation.
