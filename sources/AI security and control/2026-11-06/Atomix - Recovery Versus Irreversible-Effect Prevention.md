---
type: source
kind: paper
title: "Atomix: Timely, Transactional Tool Use for Reliable Agentic Workflows"
author:
  - Mohammadi, Bardia
  - Potamitis, Nearchos
  - Klein, Lars
  - Arora, Akhil
  - Bindschaedler, Laurent
issued: 2026-02-16
publisher: arXiv
link: http://arxiv.org/abs/2602.14849
arxiv: "2602.14849"
accessed: 2026-11-06
license: CC BY 4.0
tier: 2
areas:
  - AI security and control
  - AI infrastructure security
topics: ["Commit-time authorization for AI agents", "Application recovery, backup access and failure recurrence"]
found-by: codex-1
written-by: gpt-6
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Atomix: Timely, Transactional Tool Use for Reliable Agentic Workflows

## Provenance

Original arXiv v1 (16 February 2026), found in the dot draft and read through the downloaded article, including implementation limits and original table rows. Artifacts were not executed.

Read edition: [https://arxiv.org/html/2602.14849v1](https://arxiv.org/html/2602.14849v1).

## Who is behind it

MPI-SWS (Mohammadi, Bindschaedler), Aarhus (Potamitis, Arora), EPFL (Klein). Authors evaluate their own prototype; artifacts not executed.

## Facts

- The irreversible-email experiment uses "600 runs per mode", with two intended sends per run: 1,200 expected emails. Table 10 reports zero leakage for both Tx-Full and No-Frontier, versus 1,351 for CR and 1,200 for No-Tx; No-Tx separately lists 151 duplicates. Those accounting categories are not reconciled. (6.4.2 Irreversible effects; Table 10). As of 2026-02-16; original author research/account. ^f1
- Real-infrastructure evaluations use "30 tasks each". Table 1 gives WebArena success of 57.2% for Tx-Full versus 53.2% for checkpoint rollback, and OSWorld 37.0% versus 37.1%. Prose calls 7.8% No-Tx, while that cell belongs to No-Frontier; No-Tx is 3.3%. (6.2 RQ1; Table 1). As of 2026-02-16; original author research/account. ^f2
- WebArena rollback captures browser state but "not backend server state". Appendix A.7 reports comparable sequential-mock performance from retry without a frontier, limiting attribution of all recovery gains to frontier gating. (6.2 RQ1; A.7 Frontier vs Retry Ablation). As of 2026-02-16; original author research/account. ^f3
- Prototype deduplication is "not crash-safe". It uses in-memory state and tool-specific compensation; durable distributed logs/stores, scope enforcement and credential management remain future work. (5 Implementation; C.4 Security and Authentication). As of 2026-02-16; original author research/account. ^f4

## Views

- Mohammadi and colleagues propose transactions and progress frontiers to defer external effects until their dependencies complete, with retry and compensation for reversible work. The argument assumes correct frontier advancement and adapter classifications; stalled branches can block progress and compensation can leave unresolved effects. ^v1

## Summary

Atomix wraps agent tool calls in transactions and uses progress frontiers to decide when effects can be committed. The design separates retrying or compensating reversible work from preventing an irreversible action from escaping too early. Its implementation is a library prototype, evaluated through author-built execution modes rather than direct comparisons of production orchestration frameworks.

On the reported real-infrastructure tasks, Tx-Full and checkpoint rollback have similar success: WebArena 57.2% versus 53.2%, and OSWorld 37.0% versus 37.1%, with 30 tasks per benchmark (§6.2, Table 1). A separate 600-run-per-mode email experiment reports zero leaked sends for Tx-Full and also No-Frontier, while the leakage/duplicate accounting remains difficult to reconcile (§6.4.2, Table 10). The source itself mislabels one baseline percentage. A sequential mock ablation shows retry and compensation can deliver much of the observed recovery without frontier machinery (Appendix A.7).

The prototype assumes trustworthy progress and tool classifications. In-memory deduplication is not crash safe, security features are unimplemented, and distributed durability is future work (§5, C.4). These qualifications matter when distinguishing task recovery from an assurance that irreversible effects cannot escape.

## Key numbers

- 30 tasks per real benchmark; WebArena 57.2% versus 53.2%, OSWorld 37.0% versus 37.1% (Table 1).
- 600 runs/mode and 1,200 intended emails; Tx-Full and No-Frontier both report zero leaked emails (Table 10).

## Methods and limits

- Injected per-call faults and controlled examples; no independent replication or demonstrated adversarial scope bypass resistance.
- Compensation, browser snapshots and full VM snapshots restore different objects. Durable effect logging and distributed enforcement remain unimplemented.
