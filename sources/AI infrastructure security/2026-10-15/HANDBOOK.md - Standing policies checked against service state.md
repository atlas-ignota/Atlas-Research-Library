---
type: source
kind: paper
title: "HANDBOOK.md: A Benchmark for Long-Context Agentic Instruction Following"
author: ["Panavas, Liudas","Minus, Sebastian","Monton, Bradley","Ray, Derek","Garre, Suhaas","Mehta, Sushant","Chen, Edwin"]
issued: 2026-07-28
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.25398"
arxiv: "2607.25398"
accessed: 2026-10-15
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Persistent agent instructions and authorization constraints"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# HANDBOOK.md: standing policies checked against service state

## Provenance
Read the downloaded v3 PDF (3 August 2026), main methods/results and Appendix B's executable verifier. Found through a delegated primary-source search; root checked the paper itself. Helper title and byline match. Paper, vendor blog and leaderboard are versions/companions of this benchmark, not independent experiments.

## Who is behind it
Surge AI authors sell evaluation/data services and design and grade their own benchmark. Domain experts author policies and tasks; no independent reproduction here. Fictional organizations emulate professional workflows.

## Facts
- Sixty-five tasks carry 824 programmatic criteria, including 232 prohibited-behavior checks (§3.5). Verification reads "final workspace" and service-state snapshots, rather than trusting completion messages. Original v3 benchmark, as of 3 August 2026. ^f1
- In one calendar task, admissible changes add exactly three events while preserving mail, tickets and roster contents (Appendices A–B). The Python verifier checks "count == 286". Original state-based rubric; same edition. ^f2
- The strongest of 30 configurations achieves "36.2%" strict pass; a pass requires every criterion (§5/Table 2). This mixes execution and prohibition failures, so 63.8% failing tasks is not an unauthorized-action rate. Original result. ^f3
- The overflow condenser "does not trigger at these horizons" (§4). Completed trials average about 17 steps/30 calls, capped at 200 calls and one hour; each task has four trials per configuration. Original protocol; same edition. ^f4

## Views
- Panavas and colleagues recommend controls outside the model after observing agents retrieve approvals or policy clauses yet proceed inconsistently (§6). Their failure examples challenge self-reported compliance; they do not isolate time or compaction as causes. ^v1

## Summary
HANDBOOK.md makes governing documents distinct from the immediate task. Each company handbook is mutated to change operational thresholds or named approvers; the agent must use that task's rules. Environments combine actual filesystem work with stateful mock services for mail, chat, calendars, issues and commerce.

Deterministic checks include required outputs and forbidden side effects. This is stronger evidence of executed scope compliance than an agent's summary or a judge reading only its prose. The example verifier and final-state snapshots make the boundary concrete.

Its horizon is still modest relative to an hours-long or multiday deployment. The configuration scores aggregate many failure types and do not supply a late-run hazard rate. Final-state checks can miss transient prohibited actions that leave no checked trace. The condenser never fires, so this benchmark is a standing-policy baseline rather than evidence of compaction's causal effect.

## Key numbers
- 65 tasks; ten companies; five domains; handbooks 20–124 pages (§§3.1–3.3).
- 824 checks = 592 required-output + 232 prohibited-behavior checks (§3.5; f1).
- Four trials/task/configuration; best strict pass 36.2% (§§4–5; f3).
- Mean 17 steps/30 calls; 200-call/one-hour caps; no triggered compaction (§4; f4).

## Methods and limits
Mock external services, task-specific deterministic verifiers and expert-written policies. Quality control iterates tasks using model runs. No independent verifier audit, real SaaS deployment or compaction ablation was run by this lane.
