---
type: source
kind: paper
title: "UndoBench: Separating Task Competence from Recovery Capability in Tool-Using AI Agents"
author:
  - Sah, Dolly
  - Sah, Tanmay
  - Jain, Harshul
  - Sah, Tanya
issued: 2026-10-04
publisher: arXiv
link: http://arxiv.org/abs/2610.05622
arxiv: "2610.05622"
accessed: 2026-11-05
license: CC BY 4.0
tier: 1
areas:
  - AI security and control
topics: ["Application recovery, backup access and failure recurrence"]
found-by: codex-1
written-by: gpt-6
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# UndoBench: Separating Task Competence from Recovery Capability in Tool-Using AI Agents

## Provenance

Preprint supplied by dot escher. Read benchmark design, main experiment/results, recovery-boundary discussion and relevant appendices/limitations; artifacts were not executed. Complete openly licensed HTML article is archived separately.

## Who is behind it

Dolly Sah, Tanmay Sah, Harshul Jain and Tanya Sah identify as independent researchers. They construct and evaluate their own benchmark and the constrained EvoUndo baseline; the results are author-run sandbox experiments without independent replication.

## Versions and related records

- Read source: https://arxiv.org/html/2610.05622v1 (2610.05622v1, 2026-10-04).
- arXiv record: https://arxiv.org/abs/2610.05622.

## Facts

- The frozen lost-acknowledgment study pairs 2,880 trials/5,760 executions across twelve held-out workflows, two Llama models, two adapters and three baselines. Nominal success is 2,406/2,880; "conditional recovery success" is 1,124/2,406 (§§3–4.1). Twelve task clusters, not 2,880 independent workflows. As of 2026-10-04 preprint. Original simulated benchmark experiments. ^f1
- Naive retry produces "duplicate external effects" in 512/960 trials (§4.2). These are "strictly simulated, sandboxed software environments" (Ethical Considerations), not live payments or production incidents. As of 2026-10-04 preprint. Original simulated benchmark experiments. ^f2
- Checkpoint/restore and compensation were "excluded from the benchmark-wide factorial evaluation" (Appendix A). The headline results therefore do not compare checkpoint restoration with compensating actions. As of 2026-10-04 preprint. Original simulated benchmark experiments. ^f3
- Idempotency's server-side cache is "not evaluated for persistence across server restarts" (Appendix A). Client restart tolerance cannot establish durable server recovery. As of 2026-10-04 preprint. Original simulated benchmark experiments. ^f4

## Views

- Sah and colleagues recommend evaluating operational recovery alongside nominal competence, because recovery mechanisms address different mutation boundaries (§§7–8). The paper expressly disclaims treating sandbox success as assurance for unmonitored production or cascading/adversarial faults. ^v1

## Summary

UndoBench separates an agent's ability to complete a workflow normally from its ability to recover after an execution fault. It pairs nominal and faulted trajectories under matched seeds, then checks both final state and external-effect history. The primary frozen experiment uses twelve held-out workflows, two open-weight Llama models, two execution adapters and three recovery baselines: 2,880 paired trials or 5,760 executions. The injected fault occurs after remote mutation but before acknowledgement.

Nominal success is 2,406/2,880, while faulted success is 1,124/2,880. Conditional on nominal success, recovery is 1,124/2,406. Naive retry produces duplicate effects in 512/960 trials. These are effects in simulated software environments, not actual duplicated payments. The twelve task clusters, rather than all repeated seeds, define the independent task support.

Interpretation depends on what was evaluated. Checkpoint/restore and compensating-action baselines are excluded from the main factorial comparison. EvoUndo has deliberately restricted observability and no inverse handlers. Server-side deduplication is in-memory per episode, without testing persistence across server restarts. The exactly-once metric was reconstructed after a logging omission. Later boundary and endpoint-idempotency extensions help diagnose mechanisms, but do not alter the scope of the frozen experiment or establish durable recovery across all failure regimes. This is a useful evaluation design with explicit deployment limits.

## Key numbers

- Primary experiment: 12 held-out workflows, 2,880 pairs / 5,760 executions (§3).
- Nominal success 2,406/2,880 = 83.54%; unconditional recovery 1,124/2,880 = 39.03%; conditional recovery 1,124/2,406 = 46.72% (§4.1).
- Naive retry duplicate effects: 512/960 = 53.33% (§4.2 prose).

## Methods and limits

Author-run simulation, twelve independent task clusters, and one injected fault per trajectory. No production side effects or independent replication. Frozen main results concern post-commit acknowledgement loss; post-ACK/pre-checkpoint and compensation faults remain untested. Checkpoint/restore and compensation are excluded from the main comparison; per-episode deduplication is not durable server-state testing. Forensic exactly-once reconstruction is disclosed in Appendix C.
