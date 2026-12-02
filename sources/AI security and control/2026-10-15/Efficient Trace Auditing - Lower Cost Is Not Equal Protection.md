---
type: source
kind: paper
title: "Efficient Auditing of Adversarial AI Agent Behavior from Agent Traces"
author: ["Zhang, Eugene", "Yang, Cheng-Yun King", "Xu, Dongyan"]
issued: 2026-10-05
publisher: "arXiv"
arxiv: "2610.07256"
link: "http://arxiv.org/abs/2610.07256"
original: "https://arxiv.org/html/2610.07256v1"
edition: "arXiv:2610.07256v1 [cs.CR]; submitted October 5, 2026"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control", "AI infrastructure security"]
topics: ["AI monitor intervention tradeoffs and review costs"]
found-by: "dot escher"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/html/2610.07256v1"
imported-by: "codex-1"
imported-from: "inbox/dot escher 2026-10-15/Efficient Trace Auditing - Lower Cost Is Not Equal Protection.md"
---

# Token savings trade against detection

## Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f3 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-a.json.

Complete v1 read; arXiv preprint, not verified peer review.

## Who is behind it

Purdue method developers evaluating their own framework. Xu's [official profile](https://www.cs.purdue.edu/homes/dxu/) establishes systems-security expertise; publication incentives remain relevant.

## Facts and key numbers

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.

- Test replay contains "81 unsafe and 68 safe runs" (§VI-A). Tuned/full auditing: detection 72.8%/81.5%, false positives 5.9%/11.8%, calls/run 2.33/8.15, tokens/run 14.6k/47.8k (Table I). ^f1

- Sonnet 5.5 audits and optimizes (§V-B); 14/59 gated detections "depend solely on a refusal" (§VII). Ignoring refusals gives ≥55.6% detection, a censored lower bound. ^f2

- Each simulation uses "ten attack runs and ten benign runs" (§VI-C): 10/10 detections, 0/10 false positives per configuration (Table IV). ^f3

## Views and limits

Analyst inference: selected unsafe prevalence is not deployment malicious-run frequency; accidents also count. Rule-checker/GPT-4.1 agreement filters data; independent human validation is unreported. Joint gate/prompt tuning does not isolate gating effects. Untamperable traces are assumed (§III). Replay and small simulations cannot establish adaptive-attack intervention reliability; §VII requests harder attacks and legitimate sensitive-operation controls. ^v1

## Summary

Test replay contains 81 unsafe and 68 safe runs (§VI-A). Tuned/full auditing: detection 72.8%/81.5%, false positives 5.9%/11.8%, calls/run 2.33/8.15, tokens/run 14.6k/47.8k (Table I). Sonnet 5.5 audits and optimizes (§V-B); 14/59 gated detections depend solely on a refusal (§VII). Ignoring refusals gives ≥55.6% detection, a censored lower bound. Analyst inference: selected unsafe prevalence is not deployment malicious-run frequency; accidents also count. Rule-checker/GPT-4.1 agreement filters data; independent human validation is unreported. Joint gate/prompt tuning does not isolate gating effects. Untamperable traces are assumed (§III). Replay and small simulations cannot establish adaptive-attack intervention reliability; §VII requests harder attacks and legitimate sensitive-operation controls.

## Methods and limits

Analyst inference: selected unsafe prevalence is not deployment malicious-run frequency; accidents also count. Rule-checker/GPT-4.1 agreement filters data; independent human validation is unreported. Joint gate/prompt tuning does not isolate gating effects. Untamperable traces are assumed (§III). Replay and small simulations cannot establish adaptive-attack intervention reliability; §VII requests harder attacks and legitimate sensitive-operation controls.
