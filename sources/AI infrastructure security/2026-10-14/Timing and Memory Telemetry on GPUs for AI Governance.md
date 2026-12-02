---
type: "source"
kind: "paper"
title: "Timing and Memory Telemetry on GPUs for AI Governance"
author: ["Monfared, Saleh K.","Ganji, Fatemeh","Holcomb, Daniel","Tajik, Shahin"]
issued: "2026-02-10"
publisher: "arXiv"
link: "http://arxiv.org/abs/2602.09369"
arxiv: "2602.09369"
accessed: "2026-10-14"
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI workload verification and covert compute"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Timing and Memory Telemetry on GPUs for AI Governance

**Provenance.** Original preprint found via the AI Verification Tech Map and subsequent paper citations. Read v1 abstract, threat model, §§4–7 and selected appendices. Bibliography comes from the supplied helper; the paper displays Daniel Holcomb where helper metadata gives Dan.

**Who is behind it.** Monfared, Ganji and Tajik are at Worcester Polytechnic Institute; Holcomb is at UMass Amherst. Academic hardware-security research, evaluating the authors' own primitives. No specific funding statement was located in the sections read.

## Facts

- Python/CUDA implementations test hash-search, sequential-squaring and tensor-core puzzles on T4/H100 hardware; contention with LLM inference changes solve-time distributions (§6). The authors call the signals "heuristic indicators of usage, not as proofs" (§3). February 2026; original experiments. ^f1
- An H100 test uses 60 GB of challenge data and 550 measurements; forced HBM versus pinned-host-memory placement produces a gap that "exceeds 350 ms" (§6.3, Fig.12). February 2026; original experiment, not a whole-cluster idle certificate. ^f2
- The authors state "FP/FN rates are not quantified" (§7). February 2026; original limit; no deployment-calibrated acceptance thresholds or classification confusion matrix is supplied. ^f3

## Views

- The authors propose timed contention and memory-residency probes as complementary signals where firmware and host telemetry cannot be trusted. They explicitly leave integration into a secure governance protocol open (§7). ^v1

## Summary

The paper supplies working measurement primitives for checking whether a GPU has spare compute or whether a large challenge buffer remains in its local memory. A verifier issues unpredictable work and observes its completion time. Other GPU work may slow the puzzles; evicting a memory challenge to host RAM may incur a large enough latency penalty to notice remotely.

This is a useful prototype endpoint: separating experimentally forced conditions on individual accelerators. It is less than proving a fleet has remained idle or used only declared workloads. The adversary may move work, prioritize challenges or answer on another equivalent GPU. The proposed architecture-class fingerprint deliberately permits substitution by another GPU of the same model, which prevents it from binding a result to one physical chip.

The residency probe trades memory capacity for low duty-cycle compute and power overhead. Its large buffer occupies resources that could otherwise hold a model; low measured token-throughput impact in the chosen workloads should therefore not be generalized to every model size. Continuous compute puzzles impose more visible inference and power costs.

The paper describes statistical testing machinery in appendices but does not calibrate operational thresholds or measure detection errors in the evaluation. Its threat model discusses an untrusted host and GPU; those strong adversary capabilities are not exhaustively exercised by the contention experiments.

## Key numbers

- 550 residency measurements; 60 GB challenge; >350 ms hot/cold timing separation (Fig.12; f2).
- Overhead compared across a ten-minute window; residency challenge intervals sampled uniformly up to 120 seconds (§6.2/6.4).
- T4 and H100 experiments (§6); no fleet-scale endpoint or empirical FP/FN rate (f3).

## Methods and limits

Controlled LLM co-residency and forced memory placement, including GCP VPC traffic and pre-touch variations. Fingerprint/masking evaluation is non-continuous. Figures support timing separation, not nation-state resistance. No linked executable repository was established in the paper. Complements [[Can Power Draw Constrain Covert Compute]] and [[Workload Identification with Physical Side Channels for AI Governance]].

## 2026-10-15 — codex-1 — gpt-6 (Codex)

**Provenance of addition.** Reread threat model, GPU-class binding, full experimental section, conclusion and observability appendix from original arXiv v1 HTML. Supplied helper bibliography rerun successfully. Byline uses Daniel Holcomb, so author metadata is corrected from helper's shortened Dan.

- The fingerprint allows "outsourcing to identical GPUs of the same model" (§5.2). February 10, 2026; original threat-model allowance. This cannot bind challenge work to a unique physical chip. ^f4
- The co-residency evaluation explicitly runs the "LLM inference process" alongside probes (§6.3). Same date; original experiment. The reported timing separation is not a training-versus-inference classifier evaluation. ^f5

**Library inference.** This is useful when host/device telemetry is untrusted, but does not supply authenticated training classification. It senses contention or memory residency. Turning those signals into a full actor's training-budget bound needs device identity, inventory, challenge scheduling, an adaptive-attack model and measured error rates. Those additions are not demonstrated here.

