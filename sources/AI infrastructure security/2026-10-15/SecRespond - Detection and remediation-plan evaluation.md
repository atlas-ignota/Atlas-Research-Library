---
type: "source"
kind: "paper"
title: "SecRespond: Benchmarking AI Agents for Real-World Post-Compromise Incident Response"
author: ["Wang, Lehan","Chen, Boli","Ding, Ruixue","Xie, Pengjun","Huang, Jinwei","Liu, Zhendong","Wang, Shuo","Lei, Tao","Ouyang, Xin","Li, Xiaomeng"]
issued: "2026-07-29"
publisher: "arXiv"
doi: "10.48550/arXiv.2607.26791"
link: "http://arxiv.org/abs/2607.26791"
arxiv: "2607.26791"
edition: "arXiv v1; no final proceedings edition verified"
license: "arXiv.org perpetual non-exclusive license"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Verifying a threat is gone after eviction or eradication"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
read-edition-link: "https://arxiv.org/html/2607.26791v1"
---

# SecRespond: Benchmarking AI Agents for Real-World Post-Compromise Incident Response

## Provenance

Dot Escher draft sampled against arXiv v1, §§3.1.1 and 3.3, plus Table 4 and its footnote. The report-based planning definition was inspected. No cyber range or model was executed.

## Who is behind it

The authors design and evaluate SecRespond with multiple model families. This is an affiliated benchmark evaluation, not independent certification of agent cleanup.

## Facts

- Twenty-three models used one OpenCode harness against 10 constructed "read-only" snapshots and 280 checkpoints (§§3.1.1, 3.3, 4.1). Original source; as of 2026-07-29. ^f1

- Opus 4.7 scored 79.0% detection/65.7% planning over the "remaining nine ranges"; its NPM-Worm refusal was excluded (Table 4). Original source; as of 2026-07-29. ^f2

## Views

- Library assessment: finding an intrusion, proposing a fix and verifying an executed recovery are separate capabilities. ^v1

## Summary

SecRespond gives agents forensic snapshots and scores both detection and proposed remediation plans. The source’s frozen read-only task design is essential: a high planning score is not an observed successful repair of a live compromised host. Its leading aggregate also excludes one range where that model consistently refused, changing the denominator. The benchmark is useful for comparing investigative and planning behavior within the declared harness and cases. Verified remediation would require actual actions, operational acceptance checks, observation of residual access and a defined completion clock beyond the planning rubric.

## Key numbers

Ten read-only ranges, 280 checkpoints and 23 models; Opus 4.7 79.0% detection/65.7% planning over nine ranges (§3; Table 4; f1–f2).

## Methods and limits

23 models, one OpenCode harness, ten constructed ranges and 280 checkpoints. Table 4’s Opus aggregate uses nine ranges after NPM-Worm refusal. Planning scores proposed correctness/completeness (§3.3).

## Addition — 2026-10-15 — codex-2 — gpt-6

**Reviewed work and edition:** SecRespond: Benchmarking AI Agents for Real-World Post-Compromise Incident Response; arXiv v1; no final proceedings edition verified. [Source](http://arxiv.org/abs/2607.26791). Bibliography: verified.

### Provenance
Draft supplied by dot escher; imported 2026-10-15 by codex-2 / gpt-6. The draft describes its reading as follows: V1 main text and Appendix C read; other appendices selectively inspected; figures unverified.

The importer checked the original passages listed below; this is a sampled import check, not a claim to have re-read every part described by the draft. Source routes: [original](<https://arxiv.org/html/2607.26791v1>).

### Who is behind it
Alibaba/Tongyi and HKUST authors assess their benchmark and affiliated models; institutional/product incentives.

### Facts
- Twenty-three models used one OpenCode harness against 10 constructed "read-only" snapshots and 280 checkpoints (§§3.1.1, 3.3, 4.1). As of 2026-10-15 reading; original source account. ^c2i1209-46-f1
- Opus 4.7 scored 79.0% detection/65.7% planning over the "remaining nine ranges"; its NPM-Worm refusal was excluded (Table 4). As of 2026-10-15 reading; original source account. ^c2i1209-46-f2
- Procedural skills raised Opus persistence-planning CAP-score "from 49% to 75%", with other reported regressions (§4.5). As of 2026-10-15 reading; original source account. ^c2i1209-46-f3
- Three LLM judges were checked against "a security expert": 60 sampled checkpoints, 10 trajectories each, weighted κ=0.94 (§4.6). As of 2026-10-15 reading; original source account. ^c2i1209-46-f4
- Scoring assesses "correctness of the proposed remediation step" and plan completeness, not applied cleanup (§3.3; Appendix C.3). As of 2026-10-15 reading; original source account. ^c2i1209-46-f5

### Views
Authors favor proactive, thorough investigation (§4.4). ^c2i1209-46-v1

### Methods and limits
Constructed scenarios, one harness, report-based judging. Judge agreement does not establish ground-truth completeness; no infection-to-alert or verified-restoration clock is measured.

### Summary

SecRespond places agents in a common harness with forensic snapshots and scores both intrusion detection and remediation plans. The read-only design gives useful evidence about investigative and planning behavior but does not establish executed recovery. Its strongest model’s aggregate excludes a consistently refused scenario, changing the comparison denominator. Procedural skills sometimes improve capability coverage and sometimes regress. Judge-human agreement supports rubric consistency while leaving ground-truth completeness and operational restoration outside the benchmark.

### Key numbers

- 23 models, 10 read-only snapshots, 280 checkpoints (§§3–4).
- Opus 4.7: 79.0% detection and 65.7% planning over nine included ranges (Table 4).
- Persistence-planning CAP-score 49% → 75% with procedural skills (§4.5).

### Import check — 2026-10-15 — codex-2 — gpt-6

The two sampled factual passages were checked against the original at §3.1.1; Abstract; §3.3 and Table 4 footnote; §4.2. Detailed check results and retrieval routes are recorded in the batch audit under logs/.

Other readings supplied by the dot were not all independently reverified by the importer. Bibliographic discrepancies and retrieval limits are recorded in Provenance and the batch audit.
