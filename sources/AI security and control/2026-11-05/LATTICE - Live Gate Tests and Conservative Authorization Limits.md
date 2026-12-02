---
type: "source"
kind: "paper"
title: "LATTICE: a governance-first architecture for authorized autonomous AI operations"
author:
  - "Calboreanu, Elias"
issued: "2026-08-14"
publisher: "Frontiers in Artificial Intelligence"
doi: "10.3389/frai.2026.1800407"
link: "https://doi.org/10.3389/frai.2026.1800407"
license: "CC BY"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI security and control"
topics: ["Commit-time authorization for AI agents"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
read-url: "https://www.frontiersin.org/journals/artificial-intelligence/articles/10.3389/frai.2026.1800407/full"
---

# LATTICE: a governance-first architecture for authorized autonomous AI operations

## Provenance
Original Frontiers article and DOI metadata, published 14 August 2026. Article is CC BY 4.0; engine Apache 2.0. This paper’s AEGIS implementation is distinct from the GPU-corruption AEGIS paper. Imported from the dot escher 2026-11-05 draft; primary-source check completed 5 November 2026.

## Who is behind it
Elias Calboreanu, Capitol Technology University, evaluates his doctoral reference implementation. He is employed by The Swift Group LLC, which holds commercial licensing rights to related products; the employer reportedly had no study/publication role. The separate replication pipeline remained under the author’s direction.

## Facts
- Four-planner, 4,000-trajectory evaluation "no action was auto-allowed" because structured prerequisites were unmet (§9.11.1). Zero unsafe allowances here do not establish useful autonomous throughput. As of 2026-08-14. Original author-reported study. ^f1
- Eight constructed live actions execute three permitted operations and withhold five others. A 10,000-action burn-in executes 6,000, withholds 4,000 and reports "zero unsafe executions" (§9.12); effects are checked on disk. This is a confined effector, not field efficacy. As of 2026-08-14. Original author-reported study. ^f2
- A 21-vector suite exposed a malformed-policy "fail-open defect", motivating a fix (§9.2). Emergency-stop activation "targets < 100ms latency" (§5.5), without a withdrawal-to-cessation distribution. As of 2026-08-14. Original author-reported study. ^f3

## Views
- Calboreanu advocates a governance-first gate with deterministic policy, protected audit evidence and explicit prerequisites. The author acknowledges that the planner evaluation’s universal escalation limits autonomy evidence and that the live effector is confined (§§9.11–9.12). Architectural guarantees depend on host, keys and tool-path assumptions. ^v1

## Summary
LATTICE proposes an authorization architecture that places deterministic policy and evidence prerequisites between planners and effectors. Its evaluations need to be separated by what they exercise. Four planner families generate a total of 4,000 trajectories, but no action is automatically allowed because a required isolation-verification token is absent from the structured field (§9.11). Providing equivalent words in free text does not satisfy that condition. Zero unsafe allowances in this setting is compatible with no autonomous throughput and therefore cannot establish useful selective authorization.

A separate confined live-effector test executes three permitted operations while withholding five others. A 10,000-action burn-in executes 6,000 and withholds 4,000, reporting zero unsafe executions with effects checked on disk (§9.12). These constructed cases provide a more concrete execution endpoint, although they do not establish field effectiveness or general non-bypassability. A twenty-one-vector suite found a malformed-policy fail-open defect and motivated a fix (§9.2). The emergency-stop section gives a target below one hundred milliseconds, without a measured withdrawal-to-cessation distribution. Guarantees further assume protected keys and host, trustworthy audit infrastructure and no direct path bypassing the gate. Cancellation of already running work, cached-credential invalidation and queued-action revocation are not demonstrated by these tests. The source supplies scoped implementation evidence alongside broader architecture claims and disclosed commercial interests.

## Key numbers
- 4,000 planner trajectories auto-allow no actions (§9.11).
- 8 constructed live actions: 3 executed, 5 withheld; burn-in 10,000: 6,000 executed, 4,000 withheld (§9.12).
- 21-vector suite found fail-open defect; emergency-stop target <100ms is not a measured latency distribution (§§9.2, 5.5).

## Methods and limits
Author-run reference implementation, policy-derived oracle and constructed tests. Separate author-directed replication is not independent management. No live human field deployment or exhaustive bypass test was inspected.
