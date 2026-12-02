---
type: source
kind: paper
title: "ProbGuard: Proactive Runtime Monitoring for LLM Agent Safety via Probabilistic Prediction"
author: ["Wang, Haoyu","Poskitt, Christopher M.","Wei, Jiali","Sun, Jun"]
issued: 2025-08-01
publisher: "arXiv"
link: "https://arxiv.org/abs/2508.00500"
arxiv: "2508.00500"
doi: "10.1145/3832783.3837413"
accessed: 2026-10-21
license: "CC BY 4.0 (arXiv HTML edition)"
tier: 1
areas: ["AI security and control","AI infrastructure security"]
topics: ["AI monitor intervention tradeoffs and review costs"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# ProbGuard: Proactive Runtime Monitoring for LLM Agent Safety via Probabilistic Prediction

**Provenance.** Imported the dot draft; checked v4 HTML (2026-08-03), especially framework and sections 6-7. Bibliography was verified by arXiv ID and DOI; issued retains first submission, 2025-08-01. The DOI registry dates proceedings publication 2026-10-07. V1's title was [Pro2Guard: Proactive Runtime Enforcement of LLM Agent Safety via Probabilistic Model Checking](https://arxiv.org/html/2508.00500v1); its header was checked, not its substantive results.

**Who is behind it.** Wang, Poskitt and Sun are affiliated with Singapore Management University; Wei with Xi'an Jiaotong University. They evaluate their own monitor. Acknowledgments state support from the Lee Kuan Yew Fellowship awarded to Jun Sun by SMU. No independent replication checked.

## Facts

- In embodied-agent simulation, no monitor gives 40.63% unsafe outcomes and 59.38% completion; reflect at threshold .9 gives 14.07% unsafe and 47.74% completion; stop at .9 gives 2.60% unsafe and 10.42% completion (section 6.2, Table 2, Unsafe%/Completion% columns checked). The reflect result retains "80.4% of the unmonitored baseline" completion, not 80.4% absolute completion. As of v4, 2026-08-03; original author-reported experiment. ^f1
- Experiments use "30 traces per scenario", below the paper's certification bounds (section 7; section 6.2 describes per-task DTMC learning). The PAC guarantees "do not cover misspecification" from inadequate abstraction (section 7, Threats to Validity). As of 2026-08-03; original method and stated assurance limit. ^f2
- Uncached probabilistic inference averages "430 ms per decision cycle"; fixed-DTMC caching keeps per-decision overhead below 50 ms through 32 states (section 6.2, Computational Overhead). As of 2026-08-03; original author-reported timing, checked in prose rather than independently digitized from Figure 4. ^f3

## Views

- Wang and colleagues argue that learned symbolic transition models enable useful proactive intervention. They distinguish their small-sample empirical effectiveness from the much larger sample requirement for formal certification and identify Markov abstraction, distribution shift and predicate quality as limits (sections 4 and 7). ^v1

## Summary

ProbGuard learns a discrete-time Markov chain over predicate-based abstractions of agent states. It predicts the probability of continuing safely and intervenes when that probability falls below a chosen threshold. The framework separates offline model construction from online lookup or inference. Its theoretical discussion concerns estimation error under assumptions about the abstract stochastic process; it does not remove errors in the choice of abstraction.

The embodied experiment uses a simulated household setting and gpt-4o-mini. Table 2 shows the practical safety/usefulness tradeoff directly: reflection reduces unsafe outcomes from 40.63% to 14.07% while completion declines from 59.38% to 47.74%. Immediate stopping is more conservative but completes only 10.42% at threshold .9 (section 6.2). The separate driving evaluation uses Apollo, a neural/rule-based simulator policy, rather than an LLM agent (section 5); it should not be counted as a second LLM deployment.

The 30-trace budget falls below the sample sizes offered for certification (section 7). Cached monitoring below 50 ms through 32 states also differs from uncached inference averaging 430 ms (section 6.2). These results support feasibility under the tested abstractions and simulations, while leaving formal certification, adaptive-agent resistance and changed environments unresolved.

## Key numbers

- Unsafe/completion percentages and threshold .9: Table 2; f1.
- 30 traces per scenario below certification bounds: section 7; f2.
- Uncached 430 ms versus cached below 50 ms through 32 states: section 6.2; f3.

## Methods and limits

- Checked Table 2 against raw HTML cell/header structure, plus primary scope and timing paragraphs. Proofs, code, simulator executions and figures were not independently audited.
- **Edition/reuse distinction:** the arXiv HTML explicitly declares CC BY 4.0. The companion v4 PDF p. 1 says redistribution "requires prior specific permission and/or a fee" and has a placeholder DOI. The full text below reproduces the explicitly licensed HTML edition, not that PDF. The separate DOI registry also reports CC BY 4.0; the published body was not compared.
