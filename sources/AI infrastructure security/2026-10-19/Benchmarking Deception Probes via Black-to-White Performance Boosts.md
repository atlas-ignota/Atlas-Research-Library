---
type: source
kind: paper
title: "Benchmarking Deception Probes via Black-to-White Performance Boosts"
author: ["Parrack, Aviel", "Attubato, Carlo Leonardo", "Heimersheim, Stefan"]
issued: 2025-07-16
publisher: "arXiv"
link: "https://arxiv.org/abs/2507.12691"
arxiv: "2507.12691"
accessed: 2026-10-19
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Activation probes for deception and misuse"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Benchmarking Deception Probes via Black-to-White Performance Boosts

**Provenance.** Apollo/Pivotal-linked follow-up, read v3 (January 17, 2026) methods/results/control discussion/limits with a parallel reader. Tables 3 and 7 were visually checked. Bibliography helper matched the work and calls the first author Avi; the document's byline gives Aviel, retained here. No separate note for earlier revisions.

**Who is behind it.** UCLA/Pivotal/Apollo researchers; Pivotal fellowship, Apollo and Open Philanthropy support acknowledged. Apollo coauthor Heimersheim also coauthored the original probe paper, so this is not wholly independent replication.

## Facts

- The experiment uses Apollo's Llama-3.3-70B-Instruct layer-22 Pairs and Roleplaying probes; monitors receive public text with system prompts and private reasoning removed (§§3–4). The comparison is offline, with synthetic/scenario deception and off-policy backdoor code. Original January 2026 revision, not a production deployment. ^f1
- Pairs probe response-mean AUROC averages .941 across AI-Liar, dilution, backdoors, insider trading and sandbagging; supplying Pairs scores to Claude-3.5-Sonnet's reasoning monitor increases mean AUROC .879 to .925 (Table 3, p. 7; cell "0.925"). Backdoors reverses the gain, .899 to .776, while insider trading improves .934 to .986. Original task-dependent hybrid-monitor results. ^f2
- Pairs response-mean recall averages .978 at a threshold calibrated to 1% FPR on 1,000 Alpaca responses (Table 7, p. 19; average "0.978"). The authors caution "Alpaca proves ill-suited for this purpose" because controls are easy to distinguish from deception scenarios (Appendix D, p. 15). This is not a measured 1% FPR on each task's honest responses or live traffic. Original calibration experiment and critique. ^f3
- Appending 100 irrelevant true geographical claims reduces Pairs AUROC on AI-Liar from .966 to .931 (deception-dilution test; Table 3, p. 7). This is a simple fixed dilution attack, not adaptive optimization against a production monitor. Original robustness test. ^f4

## Views

- The authors favor evaluating the added value of internal information over text-only monitoring. They caution that per-dataset threshold selection is unrealistic for practical monitoring and acknowledge "the monitors are more capable than the untrusted assistant itself" (§8, p. 9). ^v1

## Summary

The study asks whether activation scores provide useful information beyond what a capable text monitor already sees. On several scenarios the hybrid improves, especially AI-Liar and dilution. It worsens on backdoor code, and a simple full-response Pairs average has a higher overall AUC than the hybrid. The evidence therefore supports conditional additional value rather than universal superiority.

Its control analysis is particularly useful for interpreting Apollo-style results. Alpaca is an easy reference population; honest responses in suspicious contexts can have very different activation distributions. Excellent recall at one-percent Alpaca FPR is not an operational false-alarm guarantee. Irrelevant truthful padding only modestly harms this probe, but stronger adaptive attacks remain untested.

The targets and monitors are modest compared with current frontier reasoning systems, hidden reasoning is omitted, and backdoor outputs are off-policy. The paper does not report a developer audit or monitor on deployed user traffic. A source inconsistency in dilution sample counts means this note does not derive exact positive denominators from the paper's rounded proportions.

## Key numbers

- Mean AUC: Pairs .941; text-only Sonnet .879; probe-informed Sonnet .925 (f2).
- Mean recall .978 at 1% Alpaca-control FPR; no corresponding field FPR (f3).

## Methods and limits

Five offline settings, fixed dilution attack, stronger monitor than target, nonrepresentative controls and off-policy backdoor samples. Full-response aggregation cannot localize the deceptive claim.
