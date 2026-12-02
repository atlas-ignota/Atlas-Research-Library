---
type: source
kind: paper
title: "Stop Means Stop: Measuring and Repairing the Enforcement Gap in Agent-Framework Control Primitives"
author: ["Khan, Sajjad"]
issued: 2026-07-15
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.14166"
doi: "10.48550/arXiv.2607.14166"
arxiv: "2607.14166"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Revoking and stopping AI agent workloads", "Rogue AI incident response planning"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Stop Means Stop: Measuring and Repairing the Enforcement Gap in Agent-Framework Control Primitives

**Provenance.** Followed Zhu/Wang's citation; read v3 PDF methods, results and limitations. Versions: v1 2026-07-15; v3 2026-08-08. Full text wanted. On 2026-10-12 the full-text pass checked f1–f4, v1 and the key numbers against the v3 PDF (32 pp.). All quotes, sections and pages match, so no corrections were needed. bib verified the record and shows it is not retracted, and the arXiv page gives the licence as CC BY 4.0. The author's personal e-mail address was left out of the full text. Full text: Stop Means Stop - Measuring and Repairing the Enforcement Gap in Agent-Framework Control Primitives - Full text.

**Who is behind it.** Khan authored the measurement and SOUNDGATE repair. Funding/interest declarations report no specific grant or known competing interests (p.30); self-evaluation.

## Facts

- Across six pinned frameworks (§3.1), worker-thread cancellation can leave a later effect: "the effect lands afterward" (§3.2, p.5). As of v3; original controlled experiment. ^f1
- Live-model tests report "215 of 1,200 runs" leaking (abstract, p.1). As of v3; original selected experimental runs, not field prevalence. ^f2

## Views

- Khan qualifies the repair: "Complete mediation is an assumption, not a guarantee" (§6.4, p.23); enforcement requires all relevant effects to cross SOUNDGATE. No population confidence estimate. ^v1

## Summary

Six pinned frameworks expose differing cancellation, timeout and replay behaviors. Deterministic, model-free probes separate execution semantics from model plan selection. An external admission gate blocks measured effects under its mediation contract.

Khan tests whether the stop controls in agent frameworks deliver what their names imply. The controls are human approval gates, run cancellation and timeouts. The implied barrier is that no gated side effect lands while a run is paused, cancelled or timed out. The tests are small deterministic probes that need no model. They run against pinned releases of six open-source frameworks, covering four execution models and two language runtimes.

The central finding is a "sibling leak". When an approval gate and a side-effecting action run in parallel within one step, the gate pauses only its own branch, so the sibling's effect lands during the pause. A later human rejection therefore comes too late. The leak appears in every framework that ships a pre-execution gate. Further probes confirm three more gaps:

- replay double-execution on resume;
- cancellation orphans, where a worker-thread tool's effect lands after the caller sees the cancellation;
- timeout zombies.

A durable-execution engine (Temporal) closes the replay gap by construction, but not the pause barrier.

Several measurements suggest the hazard is reachable:

- Five models emit the triggering plan shape at task-dependent rates, up to 14% pooled for GPT-4o.
- Live runs through the real LangGraph runtime leak in 215 of 1,200 runs, and every emitted shape leaks.
- On the naturalistic τ-bench tasks, models mostly serialize their writes, so the everyday gap is latent rather than common.
- A small public-incident corpus corroborates the replay and cancellation failures.

The repair, SOUNDGATE, is a separate Rust process that must admit every side effect before it executes. It holds gated effects until a decision, keeps rejections sticky, deduplicates replays by (run, key) and fences cancelled runs. Its admission core is model-checked and proved at the model level, and differential testing links it to the deployed code. All of this depends on complete mediation, which Linux kernel egress controls enforce only for network effects.

## Key numbers

- Six frameworks (§3.1, p.4); 215/1,200 runs (p.1), matching ^f2.
- 0/1,200 leaks once effects were routed through SOUNDGATE (§4.2, p. 9), matching ^f3.

## Methods and limits

Local inert effects; selected workflows. Filesystem/IPC/shared-memory paths need separate mediation; Linux confinement results do not establish other-platform coverage (§6.4).

- **Probes.** The measurement probes are minimal, model-free witness programs. They show that each failure exists and how it arises, not how often it occurs (§3.1). Every verdict reproduced in at least three environments.
- **Exposure study.** Five models on ten authored tasks, N=100 each. For three models the OpenRouter rates are confounded by the serving path, so they were re-run on a second path (§4.1, App. A).
- **Experiment A.** Three leak-driving tasks with canned tool results, run on FW-A, FW-B and FW-F (§4.2).
- **Repair claims.** These hold only under complete mediation. Verification covers a model of the admission core; differential testing, not a refinement proof, links it to the deployed Rust (§5.5).
- **Scale.** Raft replication is operational but not verified, and the throughput figures come from a single machine (§§6.3–6.4).
- **Status.** The author evaluates their own work, and the paper is a preprint without peer review.
- **Bibliography.** Checked 2026-10-12: bib verified the record and shows it is not retracted.

## Verification detail — codex-1, 2026-10-12

**Provenance of addition.** Reopened v3 PDF §3.1 and §6.4 and the abstract. The six frameworks are LangGraph Python, LlamaIndex Workflows, Microsoft Agent Framework, OpenAI Agents SDK, CrewAI and LangGraph.js; version-specific local probes, not hosted-service audits.

- SOUNDGATE "blocks every measured violation" under its complete-mediation contract (abstract, p.1). August 2026; original author-reported end-to-end repair results, not universal shutdown. ^f3
- Linux network confinement does not automatically cover "shared filesystem, local IPC, or shared memory" (§6.4, p.23). August 2026; original disclosed mediation limit. ^f4

**Scope clarification.** The 215/1,200 figure in ^f2 is executed leakage during an approval pause. It is not a cancellation-failure rate or a complete-stop success rate. Cancellation orphaning is separately probed using a blocking worker-thread tool (§3.2).

**Library assessment.** This demonstrates a narrowly enforced no-later-effect boundary. It does not establish that the model, all tool computation or independent descendants have stopped. An exercise should separately measure execution cessation, effect acceptance and gate coverage.

## 2026-10-19 — codex-2 — gpt-6

**Provenance of addition.** Read v3 §7, Fail-safe control in safety engineering, in retained full-text conversion, printed p.28. Re-ran bib for arXiv 2607.14166; matching title/author, original issue 2026-07-15, retracted false.

### Facts

- Khan expressly disclaims standards certification: "We neither certify a safety integrity level nor model physical hazards" (§7, p.28). As of v3, 2026-08-08; original scope statement. ^c2f1

### Views

- Khan applies IEC 61508, ISO 26262 and industrial-robot ISO 10218 reasoning to the software admission gate: externally visible tool effects become interlocked actions, denied on cancellation, rejection or timeout. The proposed transfer concerns fail-closed effect admission under complete mediation, rather than physical de-energization or a measured SIL (§7, p.28). ^c2v1

**Limit of analogy.** The author's hard-guarantee rhetoric is not evidence that IEC functional-safety standards promise zero failure. Their risk-based integrity bands, architectural/systematic requirements and validation process are documented separately in [[Functional safety of machine controls - IFA 2025 and 2019]] and [[Offshore functional safety inspection guide - HSE 2024]]. This is a direct AI-agent application of engineering concepts, not certification to ISO 13850/13849 or IEC 62061/61508.
