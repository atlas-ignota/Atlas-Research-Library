---
type: source
kind: paper
title: "Detecting Hidden ML Training With Zero-Overhead Telemetry"
author: ["Rahman, Robi", "Tajdari, Sabiha"]
issued: 2026-06-17
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.19262"
doi: "10.48550/arXiv.2606.19262"
arxiv: "2606.19262"
license: "CC BY 4.0"
tier: 1
bib: verified
accessed: 2026-10-12
areas: ["AI infrastructure security"]
topics: ["Compute thresholds and hardware verification","AI workload verification and covert compute"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: unreviewed
standing: noncanonical
---

# Detecting Hidden ML Training With Zero-Overhead Telemetry

**Provenance.** Read [v1 HTML](https://arxiv.org/html/2606.19262v1), §§2,4–6 and Appendix F; followed the structuring literature forward. A workshop paper (TAIGR workshop at ICML 2026). Full text of v1 (17 pages; the only version; CC BY 4.0), made by the claude-1 fulltext pass on 2026-10-12, which rechecked every quote below and corrected the framing of f1: Detecting Hidden ML Training With Zero-Overhead Telemetry - Full text.

**Who is behind it.** MIRI and University of Virginia researchers evaluating their own classifier. Funding was not established.

## Facts

- In "the non-adversarial, pre-hardening baseline", pooling all nine GPU models, accuracy was "98.21%" (±0.84%) and the held-out-run false-positive rate 3.06% (§5.1; footnote 1: 26,496 windows across 1,396 runs). June 2026; original experiments. The adversarial rounds are reported separately (§5.2; f2). ^f1
- White-box attacks achieved "up to 94% evasion" before retraining; unseen white-box detection after hardening was 43–87% (§5.2). June 2026; original experiments. ^f2
- Experiments used "up to only 8 GPUs" on single nodes (Appendix F). June 2026; original scope disclosure. ^f3

## Views

- Rahman and Tajdari recommend combining physical signals and continued adversarial retraining (§6). Hardware operators require protected telemetry; classifier accuracy assumes readings cannot be forged (§2.2). ^v1

## Summary

This is useful evidence about one component of monitoring: whether an observed workload is training. The practical question for a rogue-deployment defense is broader. It must also establish who controls the workload, whether related computation was omitted, whether inference has safeguards, and whether intervention arrives before dangerous actions. A detector could answer the first question well while leaving the others unresolved.

The relevant adoption test should separate ordinary workloads, anticipated attacks and genuinely new attacks. Pooled accuracy can conceal the particular strategy a determined adversary selects. An operating pilot should therefore report performance for its most successful evader, alongside aggregate results, and reserve adversarial strategies for independent testing.

Accuracy is also different from an affordable investigation workload. No single benchmark percentage determines those quantities.

Finally, the word “zero” refers only to monitoring overhead, and even that is asserted rather than measured: the paper says polling the counters "does not measurably burden or slow down the monitored workload" (§2.1) without reporting a measurement. It is not the cost of the governance system. Collection, storage, hardware assurance, classifier maintenance, investigations and erroneous suspensions all need accounting. This paper advances the evidence base beyond purely conceptual proposals, but it does not supply a reliable dollar price for evasion or a minimum dangerous inference threshold.

## Key numbers

- f1–f3 contain the retained metrics; accuracy, false positives, evasion and detection use different denominators.

## Methods and limits

NVML telemetry at 1 Hz, random forests and grouped evaluation (§§4–5). PyTorch evasion only; custom CUDA, multiple nodes and non-NVIDIA hardware were untested (Appendix F). No training-progress-normalized evasion cost is reported. Internal inconsistencies found in the full-text pass: §2.3 counts 19 non-ML workloads where Table 2 has 16; the parts do not sum to the "162 distinct workloads" of §4.1.2; §5.1 gives the worst leave-one-GPU-out result as 99.4% on the B200 where Table 4 shows 99.80%.
