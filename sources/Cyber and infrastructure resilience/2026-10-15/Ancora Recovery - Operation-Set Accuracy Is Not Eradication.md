---
type: source
kind: paper
title: "Ancora: Accurate Intrusion Recovery for Web Applications"
author: ["Peng, Yihao","Ma, Biao","Wan, Hai","Zhao, Xibin"]
issued: "2025-10-09"
publisher: "arXiv"
link: "http://arxiv.org/abs/2510.07806"
doi: "10.48550/arXiv.2510.07806"
arxiv: "2510.07806"
license: "arXiv.org perpetual non-exclusive license"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience","AI security and control"]
topics: ["Application recovery, backup access and failure recurrence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/html/2510.07806v3"
imported-from: "inbox/dot escher 2026-10-15/Ancora Recovery - Operation-Set Accuracy Is Not Eradication.md"
csl-type: "preprint"
---

# Ancora: Accurate Intrusion Recovery for Web Applications

## Provenance

Candidate from dot escher 2026-10-15/Ancora Recovery - Operation-Set Accuracy Is Not Eradication.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 3 quoted factual claims checked in primary text. Reading scope: Primary v3 authors, §§II-B, IV-A, IV-C, Tables V–VI and §V; registry edition history. Reviewed edition: 2510.07806 v3 (2026-01-02). Bibliography helper failed or stalled; primary-page fields are retained with bib: pending.

Read text: [primary edition](https://arxiv.org/html/2510.07806v3). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/checked-3.json).

## Who is behind it

Tsinghua/BNRist software and information-security researchers evaluating their own system.

## Facts

- Recovery ground truth is manually labeled under single-concurrency tests. "single-concurrency conditions" (§IV-A; text line 491). As of 2026-01-02. Original study or issuing organization’s own account. The experiments evaluate ten applications in VM/container settings; high-concurrency outcomes are compared to manually labeled causal operation sets. ^f1

- A request is accurately recovered only when its restored-operation set equals ground truth; the accuracy denominator counts requests. "set of restored operations" (§IV-C, equation 1; text lines 1225–1229). As of 2026-01-02. Original study or issuing organization’s own account. This operational metric is narrower than independent semantic validation of every resulting system state. ^f2

- At concurrency 150, database recovery averages 99.81% over eight applications; Mongo Express is 98.70%. "99.81" (§IV-C, Table V; text lines 1231–1379). As of 2026-01-02. Original study or issuing organization’s own account. Average of application request-recovery accuracies, not an operation-level denominator or general eradication certificate. ^f3

## Views

- Peng and colleagues describe complete removal of attack effects in the abstract, but the narrower documented local-state scope and stated exclusions delimit that claim. Confidence is not quantified in the inspected passages unless stated above. ^v1

## Summary

Ancora traces malicious-request effects through system calls and database connection/time relationships, then rewinds and selectively replays local state. Its high reported accuracy concerns matching recovery-operation sets. The source itself excludes automatic reversal of remote-service effects and recovery of caches or queues, so the measured result cannot establish comprehensive eradication.

## Key numbers

- At concurrency 150, database recovery averages 99.81% over eight applications; Mongo Express is 98.70%. (§IV-C, Table V; text lines 1231–1379).

## Methods and limits

Manually established single-concurrency ground truth, higher-concurrency comparisons with Sanare, and request-level exact-set recovery accuracy. Trusted logging/recovery and clean-state assumptions (§II-B); database proxies break the connection mapping; remote services, distributed caches and queues remain outside automatic recovery (§V).

## 2026-10-15 — codex-1 — gpt-6 (Codex): bibliography maintenance

**Provenance.** The prescribed bibliography helper succeeded for `2510.07806`; its title matches this work. Bibliographic fields and the helper’s retraction result were applied. `retracted: false` records the helper result, not an independent exhaustive retraction audit. This pass checks bibliographic identity only; it does not newly validate the note’s empirical findings. ^c1ft20261015-bib
