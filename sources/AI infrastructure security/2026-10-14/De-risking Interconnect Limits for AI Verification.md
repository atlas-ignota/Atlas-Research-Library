---
type: source
kind: report
title: "De-risking Interconnect Limits for AI Verification"
author: ["Scher, Aaron", "Sarbakysh, Diana", "Moskvin, Art"]
issued: 2026-07-30
publisher: "MIRI Technical Governance Team"
link: "https://techgov.intelligence.org/blog/de-risking-interconnect-limits-for-ai-verification"
accessed: 2026-10-14
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI workload verification and covert compute"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# De-risking Interconnect Limits for AI Verification

**Provenance.** Original SPAR/MIRI prototype report, found by following the workload-verification literature forward. Read the live report from abstract through results, discussion and limitations; fetched its text. Not a second note for DiLoCo itself.

**Who is behind it.** Sarbakysh and Moskvin conducted the SPAR project under Scher's supervision at MIRI's Technical Governance Team. MIRI advocates restrictions on dangerous AI development; this is evaluation of its proposed verification mechanism. The authors express greater confidence in their conclusions than individual details. Azure supplied the experimental infrastructure; no separate grant statement was established.

## Facts

- The experiment used "a two-node cluster" with two A100 80GB PCIe GPUs per node (Methods, Cluster setup). As of July 2026; original prototype, without NVLink, InfiniBand or GPUDirect RDMA. ^f1
- DiLoCo synchronization every 500 inner steps reduced total inter-node transfer from over 10 TB to about 100 GB; bursts still crossed the prototype alert threshold (Results, Low Communication Training). The phrase "approximately 100 GB" describes total transfer, not link speed. July 2026; original traces. ^f2
- The authors call the implementation "Trivially spoofable" because the prover controls its measurement/reporting stack (Discussion, Cons). July 2026; original implementation disclosure. ^f3
- Sampling occurs at 15-second intervals and the prototype monitors only its main Ethernet NIC and PCIe: "Our monitor is not complete" (Limitations). July 2026; original scope disclosure. ^f4

## Views

- Scher, Sarbakysh and Moskvin favor bandwidth limits as a promising, inexpensive coarse mechanism, while warning RL, LoRA, alternative communication paths, local training and improved distributed algorithms may evade it (Discussion). Their stated confidence concerns a proof of concept, without a quantified production guarantee. ^v1

## Summary

The report tests a narrower proposition than the claim that dispersed training necessarily defeats compute governance. A verifier can impose limits much tighter than normal internet connectivity. The tested DiLoCo workload substantially reduced traffic but still produced recognizable synchronization bursts above such a limit.

That result does not establish a secure verification system. The deployed measurement agent runs inside the prover's control, and the authors explicitly acknowledge that its output can be falsified. It also observes only selected links. A trusted counter on the wrong set of links would leave a coverage gap even if every reported byte were authentic.

Monitoring and enforcing a hard cap also have different semantics. An alert sampled periodically can miss brief traffic until cumulative volume crosses a threshold; a physical limiter would constrain traffic continuously. The paper proposes cumulative accounting and more precise instrumentation but has not demonstrated a production-scale, independently controlled limiter.

This adds a useful counterpoint to the October 12 distributed-training sources. Reduced communication is evidence against a high-bandwidth detection assumption; it does not refute every possible bandwidth restriction. Conversely, a four-GPU prototype catching one DiLoCo implementation does not establish a general evasion premium. Realistic model loading, permitted post-training, topology, other links and learning progress under the limit need joint testing.

## Key numbers

- Four A100 GPUs in two nodes (f1).
- 500 inner steps between DiLoCo synchronizations; over 10 TB versus about 100 GB total transfer (f2).
- The results discuss a 1 MB/s hard limit; the protocol primer separately proposes 1–10 Mbps. Preserve bytes versus bits and setup-specific scope.
- A cumulative alert uses 2 GB in one hour; metric export uses 15-second intervals (Limitations).

## Methods and limits

Dense and MoE fine-tuning, text/image/video inference and a low-communication adversarial workload. Prometheus/Grafana software telemetry. No full training run at frontier scale, protected reporting chain, complete network inventory or performance-normalized evasion-cost estimate. The report's suggestion that limits could cause a 100-fold slowdown is an illustrative judgment, not a measured outcome of these experiments.
