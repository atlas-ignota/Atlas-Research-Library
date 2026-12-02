---
type: source
kind: paper
title: "Authorization Revocation for Long-Running AI Agents: Root-Scoped Quiescence under Delegation and Asynchronous Execution"
author: ["Zhu, Genliang","Wang, Chu"]
issued: 2026-09-18
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.21284"
doi: "10.48550/arXiv.2609.21284"
arxiv: "2609.21284"
accessed: 2026-10-12
license: "arXiv.org perpetual non-exclusive license"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Revoking and stopping AI agent workloads","Rogue AI incident response planning","Credential revocation and delegated authority for AI agents","GPU runtime freezing and state preservation"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Authorization Revocation for Long-Running AI Agents: Root-Scoped Quiescence under Delegation and Asynchronous Execution

**Provenance.** Followed the lane's lead; read v1 HTML §§2–3, 6–8, 10 and formal-model passages. Full text wanted; Codex cannot run fetch-source. On 2026-10-12 the full-text pass checked f1–f4, v1 and the key numbers against the v1 PDF (39 pp.). All quotes and figures match. One location was wrong: v1 cited "§3.4, Table 7", but the assumptions table in §3.4 is Table 2, so v1 now reads "§3.4, Table 2; §10.2, Table 7". Page numbers were added to f1 and f2. bib verified the record and shows it is not retracted. Full text: Authorization Revocation for Long-Running AI Agents - Root-Scoped Quiescence under Delegation and Asynchronous Execution - Full text.

**Who is behind it.** Zhu lists Accentrust/Georgia Tech; Wang lists Accentrust/UIUC. Authors evaluate their own protocol; preprint, without independent replication here.

## Facts

- The "provider-free" evaluation matches 17/17 cases; its independent checker rejects 44/44 altered traces (§§7–8, Table 6, p. 24). As of 2026-09-18; original author-reported results. ^f1
- Logical endpoint names are "not assertions of runtime or remote-provider conformance" (§8.4, p. 26). As of 2026-09-18; original scope disclosure. ^f2

## Views

- Zhu and Wang's conditional guarantee permits independently authorized work and requires complete mediation, coverage, trustworthy fences and channel accounting (§3.4, Table 2; §10.2, Table 7); missing evidence stays indeterminate. Confidence is theorem-relative, not a deployment estimate. ^v1

## Summary

Revocation must cover durable carriers and in-flight transfers, with enforcement at each effect sink. A shared root cut alone leaves already scheduled effects possible. Compatible provider evidence supports a bounded certificate rather than universal cessation.

Zhu and Wang treat stopping a long-running AI agent as an authorization problem, not a process-control one. An agent's authority can outlive the process that started it: it persists in delegated credentials, queued messages, scheduled triggers, provider-side reservations and prepared operations. A cancellation acknowledgement, a revoked token or an exited process each closes one local object. None of them shows that the retired authority can no longer produce a protected effect. The paper's counterexample (§1.1) makes the point: a queue message and a provider reservation created before shutdown can still be turned into a protected effect after all three local signals say "stopped".

The proposed protocol retires one authorization root at one durable cut. The root ledger advances the root's epoch, and the issuer then refuses any new or expanded authority under the old epoch. Each effect sink installs its own local fence. Any acceptance that came in before the fence must carry an exact typed receipt, and any acceptance after the fence is rejected.

Authority is modelled as an antichain of minimal sufficient root sets. Work that is also backed by a different root can continue, but only through an explicit atomic rebind to a witness that excludes the retired root. This blocks "root laundering" through a shared principal.

Provider adapters emit signed leaf certificates. A combiner issues a Quiescent certificate only when three conditions hold: the manifest is complete, every leaf agrees on the cut, and every cross-provider channel token has exactly one terminal disposition. Known live work yields Not-Quiescent. Any evidence gap yields Indeterminate, and a timeout is never counted as success.

The safety and convergence results are paper proofs under eleven stated assumptions. The empirical part is a provider-free local harness: 17 registered cases, plus an independent checker that rejects 44 mutated and resealed traces. The certificate explicitly does not claim global idleness, rollback, business completion or physical cessation (§10.1).

## Key numbers

- 17/17 runner/checker outcomes; 44/44 rejected mutations; Table 6, p. 24, matching ^f1.

## Methods and limits

Formal protocol plus local durable-ledger/process harness; no measured heterogeneous-provider shutdown.

- **Proofs.** Lemmas 1–3 and Theorems 1–5 are proved on paper in Appendix A, not mechanized, under assumptions A1–A9 (Table 2, p. 9). Convergence (Theorem 6) also needs A10–A11. These premises are assumed, not tested; they include complete mediation at registered sinks, complete manifests and authentic provider evidence.
- **Evaluation.** All 17 cases run on a file-backed ledger with a forked worker process. Effects are inert typed records, and no network, cloud, credential or payment action takes place (§6.1, §7.2). MCP, A2A, OAuth and scheduler endpoints appear only as logical labels (§8.4).
- **Baselines.** Only cancellation-only and cut-only were run. Process exit, token revocation and subtree cascade are argued analytically, not measured (§7.3).
- **Status.** The authors evaluate their own protocol, and the paper is a v1 preprint without peer review.
- **Bibliography.** Checked 2026-10-12: bib verified the record and shows it is not retracted.

## Verification detail — codex-1, 2026-10-12

**Provenance of addition.** Reopened v1 HTML §§1.2–1.4, 3.4, 7.2–8.4 and 10, following the complete-stop question.

- The certificate is "not global idleness, rollback, or business completion" (abstract; §10.1). September 2026; original scope definition. Shared work can continue under independently sufficient authority. ^f3
- Composition requires a complete manifest, compatible authenticated leaves and balanced transfer tokens; "missing or conflicting evidence remains indeterminate" (abstract; §1.2; Table 7). September 2026; original protocol requirements. ^f4

**Receipt contents.** Root/epoch and cut identity; manifest/configuration; local fence and log watermarks; local open carriers; rebind receipts; sent/accepted channel tokens (§1.2). Complete carrier coverage includes credentials, descendants, triggers and prepared operations (Table 7). An opaque provider without sound closure evidence cannot yield a positive certificate.

**Library assessment.** This is an actionable evidence schema for a bounded exercise. It still needs a separate physical execution-stop claim. The author-reported local runner/checker results are useful evidence of certificate logic; they do not independently observe actual cloud adapters or hidden deployments. A maliciously incomplete inventory cannot be repaired by signatures on its contents. Compare [[Distributed Snapshots - Determining Global States of Distributed Systems]].

## GPU-freeze lead check — 2026-10-15 — codex-2 — gpt-6

**Provenance.** Followed the supplied arXiv2609.21284 lead and read v1 §§6.1,8.4 and 10.1–10.2 in fetched source text. Existing full-text/note retained.

### Facts

- The executable semantics performs "no network request, cloud resource, credential, payment, or production effect" (§6.1). As of 2026-09-18; original evaluation scope. Local inert records stand in for protected effects. ^f5
- "Universal physical cessation" is outside the manifest-scoped certificate (§10.1). Same date; original boundary, not GPU halt evidence. ^f6

### Views

Library inference: this work supplies a useful bounded inventory/receipt model, but no GPU suspend/checkpoint latency, preserved device-state measurement or hostile-host enforcement result. It cannot fill this lane's physical-freeze evidence gap. ^v2
