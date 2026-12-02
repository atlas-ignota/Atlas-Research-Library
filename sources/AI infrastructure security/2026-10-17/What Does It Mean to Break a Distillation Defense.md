---
type: source
kind: paper
title: "What Does It Mean to Break a Distillation Defense?"
author: ["Libon, Lena", "Peetathawatchai, Pura", "Aerni, Michael", "Paleka, Daniel", "Tramèr, Florian"]
issued: 2026-06-23
publisher: "arXiv"
arxiv: "2606.25059"
link: "https://arxiv.org/abs/2606.25059"
edition: "arXiv v2, 2026-07-13"
license: "arXiv.org perpetual non-exclusive license"
tier: 1
accessed: 2026-10-17
areas: ["AI infrastructure security"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# What Does It Mean to Break a Distillation Defense?

**Provenance.** Independent ETH Zurich case study, found by forward searches from ADS. Read arXiv v2 §§3–5 and relevant appendix comparisons; arXiv bibliography verified. Public PDF downloaded, but its deposit license supplies no explicit downstream republication grant; full text awaits a suitable reproduction basis.

**Who is behind it.** ETH Zurich machine-learning security researchers, with no author overlap with Savani's ADS paper. They advocate stronger threat-model reporting. Their experiments are independent of ADS's authors; references to provider deployments are secondary and are not retained here as verified deployment facts.

## Facts

- The ADS case study uses DeepSeek-R1-Distill-Qwen-7B, Qwen2.5-3B defence proxy and Llama-3.2-3B student. Distinct prompts D=5,231; total calls Q range from D through 1.5D, 2D, 3D and 4D, at most 20,924 calls by multiplication (§4). Removing repetitions "requires no additional queries" (§4.1) and raises student accuracy above the undistilled baseline throughout the high-utility regime, teacher accuracy at least 70%. Original independent experiments, as of 2026-07-13. ^f1
- With repetition deletion and max-2 requerying, Q≥2D nearly recovers temperature-sampling student accuracy for the three weakest tested defence strengths (Figure 4; §4.2). The legitimate-user-matched budget curve is "interpolated", not a separately measured attack; expected retries count only prompts solved within 16 attempts, exceeding 90% in the high-utility regime. Original experiment plus interpolation, 2026-07-13. ^f2
- Prefilling the response with the single token "First" adds approximately five student accuracy points across tested budgets, beyond repetition deletion and requerying; higher budgets approach temperature-sampling performance across the high-utility regime (§4.3; Figure 5). This requires an API permitting response prefill. Original independent experiment, 2026-07-13. ^f3
- The discussion of "distributing queries across multiple accounts" (§4.2) motivates larger aggregate budgets; it does not describe an implemented account-splitting or detector-evasion experiment. Original description of the experiment's scope, 2026-07-13. ^f4

## Views

- Libon and colleagues recommend specifying query budget, distinct-prompt budget and API interface separately. They argue that a defence score without these assumptions can create false confidence (§5), reasoning from the case study rather than a claim that every output defence fails. ^v1

## Summary

This study tests ADS under progressively stronger attacker capabilities. Even with the original number of calls and prompts, deleting repetitive text improves the student; reallocating that same budget contributes less. Repeated querying then narrows the defence's apparent benefit. Adding response prefill changes the interface and weakens it further.

The paper explicitly relates allowed attack budgets to legitimate users' extra retries under degraded outputs. This is a useful way to expose collateral cost, but the matched curve is interpolated and its retry estimate excludes the hardest prompts. Correctness-based requerying also presumes an ability to recognize wrong answers, readily available in the benchmark but not universal in deployment.

The work evaluates one mathematical task and model triple, not industrial collection. It tests aggregate budget and interface sensitivity without operating real accounts, provider monitoring or enforcement. Its strongest conclusion concerns the dependence of claimed robustness on assumptions.

## Key numbers

- D=5,231 prompts; Q up to 4D=20,924 calls (§4; f1).
- Approximately +5 student accuracy points from one-token prefill (§4.3; f3).
- Matched legitimate retry estimate considers at most 16 attempts and omits unsolved prompts (§4.2; f2).

## Methods and limits

Figures provide curves rather than exact per-point tables; no invented final-accuracy values are inferred from them. Local compute is treated as free in the access-budget model. No logprob access, Q<D selection, service filtering or cross-account enforcement is tested. See [[Antidistillation Sampling]] and [[The Distillation Game - Adaptive Evaluations and Efficient Defenses]].
