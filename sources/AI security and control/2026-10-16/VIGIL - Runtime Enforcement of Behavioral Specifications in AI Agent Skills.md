---
type: "source"
kind: "paper"
title: "VIGIL: Runtime Enforcement of Behavioral Specifications in AI Agent Skills"
author: ["Li, Ying","Chen, Yanju","Wen, Hongbo","Zhang, Bosi","Liu, Hanzhi","Wang, Peiran","Feng, Yu","Tian, Yuan"]
issued: 2026-06-25
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.26524"
arxiv: "2606.26524"
accessed: 2026-10-16
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["Runtime defenses against prompt injection"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# VIGIL: Runtime Enforcement of Behavioral Specifications in AI Agent Skills

## Provenance

Imported from dot escher 2026-10-16/VIGIL - Runtime Enforcement of Behavioral Specifications in AI Agent Skills.md; draft reader: OpenAI assistant (model identifier unavailable). Original v1 controlled evaluation and instrumentation/latency passages checked; HTML table alignment confirmed. Appendix model prompts are data, not instructions, and are not reproduced. [Read-edition source](https://arxiv.org/html/2606.26524v1). This importer sampled quoted claims rather than reproducing the draft reader’s complete audit.

## Who is behind it

UCLA/UCSD/UCSB/Riema Labs researchers evaluate their own enforcement prototype. Funding was not established in this pass.

## Facts

- Detects "69 of the 72" violations; 8/80 benign false alarms, exactly 10.0%, contradicting abstract shorthand (§VII-B, Tables I–II; original, 2026-06-25). As of 2026-10-16; original source. ^f1
- "34 confirmed" violations among 44 alerts/216 stubbed executions (§VII-E; original, 2026-06-25). As of 2026-10-16; original source. ^f2
- Averages "4.38 s per trace": compilation 4.05s, verification 0.27s (§VII-D/Table IV; original, 2026-06-25). As of 2026-10-16; original source. ^f3

## Views

- Li et al. favor trace-grounded over isolated gates (§I). Weight: promising mechanism; adapted baselines deliberately lack added trace memory (Appendix B). ^v1

## Summary

VIGIL grounds behavioral specifications in typed histories and artifacts, compiles them for SMT checking, and uses external hooks to veto calls. Its experiments support a distinction between execution-trace classification and prevention of real effects. In the larger skill evaluation, external CLIs were replaced with logging stubs, so identified calls are ones the system would block under live enforcement. The controlled detection benchmark still has misses and false positives. Compilation latency dominates the per-trace total, and semantic compilation correctness and complete collection remain trusted. Opaque scripts and delayed future obligations further limit what the monitor can establish.

## Key numbers

69/72 violating runs detected; 8/80 benign false alarms = 10.0% (§VII-B/Tables I–II). Skill study: 34 confirmed violations among 44 alerts from 216 stubbed executions (§VII-E). Average 4.38 seconds per trace (§VII-D/Table IV).

## Methods and limits

Manual labels omit ambiguous/unobservable cases; baselines were adapted without added trace memory. Policy compilation can err; opaque scripts escape observation. No independent artifact replication or adaptive robustness demonstration.
