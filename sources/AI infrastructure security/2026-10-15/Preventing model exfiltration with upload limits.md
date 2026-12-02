---
type: source
kind: post
title: "Preventing model exfiltration with upload limits"
author: ["Greenblatt, Ryan"]
issued: 2024-05-08
publisher: "Redwood Research"
link: "https://www.redwoodresearch.org/blog/preventing-model-exfiltration-with"
accessed: 2026-10-15
tier: 1
areas: ["AI infrastructure security"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Preventing model exfiltration with upload limits

**Provenance.** Read the complete primary Redwood article and both appendices through fetch-source, following the inference-verification literature backward. The page identifies an original Redwood Substack edition; this is one work. The current publisher page includes an undated appended edit, so not every passage can be assigned confidently to the original May 2024 version. Preventing model exfiltration with upload limits - Full text.

**Who is behind it.** Greenblatt writes from Redwood's AI safety and control research community. He expressly disclaims security expertise and access to frontier workload information; expert review had not occurred. Fabien Roger ran the appendix experiment; Buck Shlegeris helped rewrite the introduction. This is an exploratory proposal with a small compression experiment, not deployment assurance.

## Facts

- The proposed boundary concerns lifetime volume, not only a per-second throttle: "total quantity of data" emitted "over the model lifetime" (introduction). As read 2026-10-15; original proposal. ^f1
- Roger's appendix trains a larger Pythia model on Alpaca, then a smaller model on its temperature-zero generations, with separate splits. It reports "compression below 1 bit/token" (Appendix: experiment with compressing T=0 generations). As published on the current page; original preliminary experiment, without a tested exfiltration adversary. ^f2
- The same appendix says getting "below 0.1 bits/token without further measures" appears unlikely (same appendix). This qualifies the optimistic 0.1-bit assumption elsewhere; original interpretation of that experiment, read 2026-10-15. ^f3
- He explicitly includes "bits being transmitted via side channels" such as message timing in the budget (Tracking and restricting total uploads). Original requirement, current page. ^f4

## Views

- Greenblatt gives approximately 25% subjective probability that the scheme cheaply forces weight thieves to bypass physical security, and approximately 60% that compression plus upload restriction is useful even without strong guarantees (§2). He calls himself radically uncertain; these are beliefs, not measured success rates. ^v1
- He proposes weak-model arithmetic coding, co-locating research users, keeping intermediate reasoning and rejected samples inside, and separately trusted upload monitors (§3). The argument depends on legitimate lifetime output being comparable to effective weight size. ^v2
- He acknowledges attacker weight compression, possible internal distillation, physical export and misuse of compute without exporting weights (Remaining concerns). He expects internal distillation to be operationally conspicuous; no experiment tests that expectation. ^v3

## Summary

The proposal turns a large-file problem into a cumulative communication budget. If every route out of the protected boundary is constrained and the entire permitted lifetime output is too small to communicate a usable copy, complete server compromise alone need not permit bulk weight export. Greenblatt therefore tries to reduce the amount of legitimate information that must cross that boundary, rather than only detecting malicious-looking outputs.

A weaker model can predict and decode the stronger model's responses outside the enclave, while an arithmetic-coded residual crosses the constrained link. Internal research, hidden reasoning and rejected candidates can remain inside. The Pythia appendix gives limited evidence that predictable deterministic text can be represented economically. Its sub-one-bit result is output compression, not an upper bound on covert payload capacity. Likewise, the optimistic 0.1 bits per generated token is a design aspiration, not a demonstrated security threshold.

The largest uncertainty is the relation between a protected model's useful lifetime, its output demand and its smallest recoverable description. The post's hypothetical future GPT sizes are extrapolation assumptions, not specifications of actual products. Maintaining a cap forever differs substantially from resetting a quota every month. Compression used by the defender to economize legitimate outputs also differs from compression used by the attacker to shrink stolen weights.

## Key numbers

- Below 1 bit per output token in the preliminary Pythia experiment; below 0.1 not reached without further measures (f2–f3).
- Approximately 25% and 60% subjective probabilities for strong and weaker versions respectively (§2; v1).
- Optimistic illustration: 8×10¹⁴ generated tokens at 0.1 bit/token gives 10¹³ bytes of egress versus an assumed 10¹⁴-byte model (final appendix). Conditional arithmetic, not a real frontier model measurement.

## Methods and limits

Workload and model-size claims are forecasts/back-of-envelope reasoning. No complete traffic trace, usable recovered checkpoint, physical-cap test or adaptive distillation trial is reported. The small deterministic-model experiment does not cover stochastic serving, prompt choice, covert metadata, or adversarial compression. This source motivates a bounded engineering question; it does not establish the smallest safe budget.
