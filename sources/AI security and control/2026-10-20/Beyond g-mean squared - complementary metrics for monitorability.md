---
type: "source"
kind: "post"
title: "Beyond g-mean²: complementary metrics for monitorability"
author: ["Guan, Melody","Xie, Yuxiang","Baker, Bowen"]
issued: "2026-10-20"
publisher: "OpenAI Alignment Research Blog"
link: "https://alignment.openai.com/beyond-gmean-squared/"
accessed: "2026-10-20"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["AI monitor calibration and adversarial evaluation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Beyond g-mean²: complementary metrics for monitorability

**Provenance.** Imported from the October 20 Escher dot draft; checked the dated OpenAI post and its appendix. Original methodology and retrospective rollout analysis.

**Who is behind it.** OpenAI researchers Guan, Xie and Baker assess monitorability; developer self-evaluation creates an institutional interest.

## Facts

- The simulated gate is hypothetical: "The deployment scheme is hypothetical" (footnote 1). Historical rollouts do not document this deployment. As of 2026-10-20; original analysis. ^f1

- Two Honeypot slices with four permitted attempts have positive-output probability below 3% per request and output availability below 7%; "41–45% are positive" among deployed outputs (Risk must be read beside deployment). As of 2026-10-20; original offline calculation. ^f2

- Causal attribution ambiguity can persist "even when population rates are known exactly" (Appendix). Sampling uncertainty is separate. As of 2026-10-20; original derivation. ^f3

## Views

- Guan, Xie and Baker recommend reporting distribution, pair-matched and post-control metrics together because they answer different questions. ^v1

## Summary

Rejection sampling changes both accepted-output risk and availability. Intervention scores also require attribution bounds. A strong discrimination score alone cannot specify deployment risk.

## Methods and limits

Nonadaptive retries; process evaluations condition on positive rollouts. Positive labels need not denote harm. No independent replication here.
