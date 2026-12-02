---
type: topic
title: "Decentralized GPU capacity and utilization evidence"
areas: ["AI infrastructure security"]
updated: 2026-10-17
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Decentralized GPU capacity and utilization evidence

**Scope.** Dated marketplace GPU counts, hiring and running-job states, utilization claims, reward populations and evidence of useful model serving on decentralized compute. [[Cloud-provider safeguards and enforcement coverage]] covers provider powers and safeguard coverage; [[Agent compute purchasing and onboarding]] covers purchase routes and identity checks.

## Overview

- **Akash’s contemporaneous API fields disagree about active GPUs.** Its October 16, 2026 dashboard reports 163 in one field and 252 in another; the source does not reconcile them. [Akash Network undated f2](../sources/AI%20infrastructure%20security/2026-10-16/Akash%20Console%20GPU%20capacity%20and%20lease%20snapshot%20-%20October%202026.md)
- **io.net and Nosana expose activity states with different units.** io.net lists 1,466 hired GPUs; Nosana lists 997 running jobs. Neither field independently establishes paid useful inference. [io.net undated f1](../sources/AI%20infrastructure%20security/2026-10-16/io.net%20Explorer%20-%20Hired%20GPUs%20by%20class%20October%202026.md) [Nosana undated f1](../sources/AI%20infrastructure%20security/2026-10-16/Nosana%20Explore%20-%20Running%20jobs%20by%20GPU%20market%20October%202026.md)
- **Large-model serving claims and small benchmarks need their original scope.** Akash’s token aggregate spans model sizes through 405B, while the SCA poster omits model and concurrency details for its TPS result. [Horn 2025 f1](../sources/AI%20infrastructure%20security/2026-10-16/Scaling%20the%20Supercloud%20-%20Akash%20405B%20inference%20claims.md) [Choi undated f2](../sources/AI%20infrastructure%20security/2026-10-16/Comparative%20Analysis%20of%20GPU%20Cloud%20Providers%20for%20AI%20-%20SCA%202026%20poster.md)
- **Rewards and noncommercial background jobs confound utilization comparisons.** Akash’s subsidy applicant leaves its usage definition unstated, while Nosana describes its spare-capacity research programme as noncommercial. [isaac9905 2026 f1](../sources/AI%20infrastructure%20security/2026-10-16/Akash%20PIP3.5%20-%20GPU%20rental%20utilization%20and%20subsidy%20renewal.md) [Nosana 2025 f2](../sources/AI%20infrastructure%20security/2026-10-16/Nosana%20spare%20capacity%20-%20Folding%20at%20Home%20and%20utilization%20confound.md)

- **A claimed cross-provider benchmark does not supply metered utilization.** Token Arena computes joules per token using reported utilization or an assumed 70%; this cannot verify rented GPU-hours. [Gao 2026 f2](../sources/AI%20infrastructure%20security/2026-10-16/Token%20Arena%20-%20Decentralized%20endpoint%20coverage%20and%20measurement%20limits.md)

## Facts

### Platform fields and observed job states

- Akash’s October 16, 2026 dashboard response reports 163 activeGPU in its current data but 252 in a separate network-capacity field; these distinct fields were unreconciled and are not chip busy-time measurements. [Akash Network undated f2](../sources/AI%20infrastructure%20security/2026-10-16/Akash%20Console%20GPU%20capacity%20and%20lease%20snapshot%20-%20October%202026.md)

- io.net’s October 16, 2026 marketplace API reports 1,469 GPUs, including 1,466 hired and three idle; these are platform hiring fields rather than independently verified useful-computation measurements. [io.net undated f1](../sources/AI%20infrastructure%20security/2026-10-16/io.net%20Explorer%20-%20Hired%20GPUs%20by%20class%20October%202026.md)

- Nosana’s October 16, 2026 public endpoints show 997 running jobs across 343 Premium and 654 Community states; these job states do not establish leased-GPU counts or paid useful inference. [Nosana undated f1](../sources/AI%20infrastructure%20security/2026-10-16/Nosana%20Explore%20-%20Running%20jobs%20by%20GPU%20market%20October%202026.md)

### Model-serving claims and benchmark limits

- Akash’s January 2025 retrospective claims AkashChat served Llama 3.1 sizes through 405B and processed over fifteen billion aggregate tokens; that aggregate does not measure 405B throughput or independent deployment capacity. [Horn 2025 f1](../sources/AI%20infrastructure%20security/2026-10-16/Scaling%20the%20Supercloud%20-%20Akash%20405B%20inference%20claims.md)

- A SCA 2026 poster reports Akash RTX 4090 inference around 3,710 TPS, but omits model, concurrency, token lengths, sample size and uncertainty; it does not establish network-wide frontier inference capacity. [Choi undated f2](../sources/AI%20infrastructure%20security/2026-10-16/Comparative%20Analysis%20of%20GPU%20Cloud%20Providers%20for%20AI%20-%20SCA%202026%20poster.md)

- Gao and colleagues calculate joules per token rather than meter energy, using vendor utilization or a 70% assumption; Token Arena therefore supplies no measured decentralized-GPU rental or duty-cycle estimate. [Gao 2026 f2](../sources/AI%20infrastructure%20security/2026-10-16/Token%20Arena%20-%20Decentralized%20endpoint%20coverage%20and%20measurement%20limits.md)

### Subsidies, background work and population definitions

- Akash PIP3.5 reports H100 usage of 59.30% for December 2024–November 2025; the subsidy applicant does not specify averaging or whether usage means rental rather than chip busy time. [isaac9905 2026 f1](../sources/AI%20infrastructure%20security/2026-10-16/Akash%20PIP3.5%20-%20GPU%20rental%20utilization%20and%20subsidy%20renewal.md)

- Nosana calls its spare-capacity Folding@Home programme noncommercial in November 2025; the programme description supplies no measured current share of network jobs and cannot establish commercial inference demand. [Nosana 2025 f2](../sources/AI%20infrastructure%20security/2026-10-16/Nosana%20spare%20capacity%20-%20Folding%20at%20Home%20and%20utilization%20confound.md)

- Golem’s roadmap reports multi-GPU provider code released and Modelserve development paused; code release and historical GPU interest do not measure currently rented accelerators or useful frontier-model inference. [Golem Factory GmbH undated f1](../sources/AI%20infrastructure%20security/2026-10-16/Golem%20AI%20roadmap%20-%20Multi%20GPU%20release%20and%20Modelserve%20pause.md)

- Render’s RNP-019 explicitly distinguishes general/AI nodes from legacy rendering nodes because hardware and software requirements differ; cumulative legacy-node totals therefore do not measure the live AI-compute population. [Render Foundation 2025 f1](../sources/AI%20infrastructure%20security/2026-10-16/Render%20RNP-019%20-%20AI%20compute%20nodes%20and%20availability%20rewards.md)

- Render Foundation’s implemented proposal authorizes up to 100 enterprise nodes and an alpha ceiling equivalent to 1,200 H200 GPUs; these are programme limits, with procurement matched to requests, rather than observed rented capacity. [Render Foundation 2025 f1](../sources/AI%20infrastructure%20security/2026-10-16/Render%20RNP-021%20-%20Enterprise%20GPU%20capacity%20cap%20and%20block%20rentals.md)

## Views

- Overclock Labs, the PIP3.5 fund applicant, favors renewing older GPU classes because it says current users rely on them; this is the applicant’s demand assessment. [Overclock Labs v1](../sources/AI%20infrastructure%20security/2026-10-16/Akash%20PIP3.5%20-%20GPU%20rental%20utilization%20and%20subsidy%20renewal.md)

- Nosana presents background scientific work as a benefit of flexible decentralized infrastructure; that value claim does not measure commercial inference demand. [Nosana v1](../sources/AI%20infrastructure%20security/2026-10-16/Nosana%20spare%20capacity%20-%20Folding%20at%20Home%20and%20utilization%20confound.md)

### Platform fields and observed job states

- The Chutes API snapshot distinguishes provisioned inventory, requested allocation and completed inference calls; those observations support different service claims and do not independently authenticate model weights, clients or physical devices. [Chutes Global Corp undated v1](../sources/AI%20infrastructure%20security/2026-10-16/Chutes%20-%20Assigned%20GPU%20inventory%20and%20completed%20inference%20October%202026.md)

## Contradictions

The cited observations retain their separate populations, dates and endpoints; no common causal or prevalence estimate is established.

## Key numbers

The dated counts and their denominators are recorded with the findings above.

## Open questions

Related existing questions are linked from the neighboring topics named in Scope.

## Gaps

No common audited GPU-hour denominator, one-job/one-GPU mapping, reconciliation of inconsistent active fields, or independent large-model serving census is established by these sources.

## Sources

- [Akash Console public network data — GPU capacity and lease snapshot, 16 October 2026](../sources/AI%20infrastructure%20security/2026-10-16/Akash%20Console%20GPU%20capacity%20and%20lease%20snapshot%20-%20October%202026.md) · tier 1 · dataset · undated
- [Chutes public GPU inventory and inference utilization snapshot — 16 October 2026](../sources/AI%20infrastructure%20security/2026-10-16/Chutes%20-%20Assigned%20GPU%20inventory%20and%20completed%20inference%20October%202026.md) · tier 1 · dataset · undated
- [io.net Explorer public marketplace snapshot — hired GPUs by accelerator class, 16 October 2026](../sources/AI%20infrastructure%20security/2026-10-16/io.net%20Explorer%20-%20Hired%20GPUs%20by%20class%20October%202026.md) · tier 1 · dataset · undated
- [Nosana Explore public API — running jobs by GPU market, 16 October 2026](../sources/AI%20infrastructure%20security/2026-10-16/Nosana%20Explore%20-%20Running%20jobs%20by%20GPU%20market%20October%202026.md) · tier 1 · dataset · undated
- [PIP3.5 — GPU Capacity Maintenance via Provider Incentive Program](../sources/AI%20infrastructure%20security/2026-10-16/Akash%20PIP3.5%20-%20GPU%20rental%20utilization%20and%20subsidy%20renewal.md) · tier 2 · report · 2026
- [RNP-019: Emissions/Rewards for Initial General and AI Compute Network Nodes, a.k.a. the Render Compute Network](../sources/AI%20infrastructure%20security/2026-10-16/Render%20RNP-019%20-%20AI%20compute%20nodes%20and%20availability%20rewards.md) · tier 2 · report · 2025
- [RNP-021: Expansion of RNP-019 to Include Enterprise-Grade Compute](../sources/AI%20infrastructure%20security/2026-10-16/Render%20RNP-021%20-%20Enterprise%20GPU%20capacity%20cap%20and%20block%20rentals.md) · tier 2 · report · 2025
- [Scaling the Supercloud](../sources/AI%20infrastructure%20security/2026-10-16/Scaling%20the%20Supercloud%20-%20Akash%20405B%20inference%20claims.md) · tier 2 · post · 2025
- [AI](../sources/AI%20infrastructure%20security/2026-10-16/Golem%20AI%20roadmap%20-%20Multi%20GPU%20release%20and%20Modelserve%20pause.md) · tier 3 · webpage · undated
- [Comparative Analysis of GPU Cloud Providers for AI: Performance, Stability, and Cost-Efficiency](../sources/AI%20infrastructure%20security/2026-10-16/Comparative%20Analysis%20of%20GPU%20Cloud%20Providers%20for%20AI%20-%20SCA%202026%20poster.md) · tier 3 · paper · undated
- [Nosana’s Spare GPU Capacity Is Now Powering Scientific Research](../sources/AI%20infrastructure%20security/2026-10-16/Nosana%20spare%20capacity%20-%20Folding%20at%20Home%20and%20utilization%20confound.md) · tier 3 · post · 2025
- [Token Arena: A Continuous Benchmark Unifying Energy and Cognition in AI Inference](../sources/AI%20infrastructure%20security/2026-10-16/Token%20Arena%20-%20Decentralized%20endpoint%20coverage%20and%20measurement%20limits.md) · tier 3 · paper · 2026
