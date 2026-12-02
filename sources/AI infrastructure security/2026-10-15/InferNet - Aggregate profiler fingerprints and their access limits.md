---
type: "source"
kind: "paper"
accessed: 2026-10-16
areas: ["AI infrastructure security"]
topics: ["AI workload verification and covert compute"]
found-by: "codex-2"
written-by: "gpt-6"
status: "unreviewed"
standing: "noncanonical"
title: "InferNet: Exploiting Aggregate GPU Profiles as Side-Channel for DNN Architecture Inference"
author: ["Anwar, Raja Hasnain","Weiss, Jonah O’Brien","Alves, Tiago","Kundu, Sandip","Raza, Muhammad Taqi"]
issued: 2023-04-06
publisher: "arXiv"
link: "http://arxiv.org/abs/2304.03388"
doi: "10.1145/3811923"
arxiv: "2304.03388"
license: "CC BY 4.0"
tier: 1
bib: verified
retracted: false
---

# InferNet: Exploiting Aggregate GPU Profiles as Side-Channel for DNN Architecture Inference

## Provenance
Read v2 PDF/HTML §§5–8 and Tables 5,8–10. DOI helper returned 404; sequential arXiv helper returned 429, so bibliography/retraction status is pending. Fields come from this edition; PDF/HTML include Raza, whom the abstract-page byline omits. The same identifier's [2023 v1](https://arxiv.org/abs/2304.03388v1) is titled EZClone; [related journal DOI](https://doi.org/10.1145/3811923) is listed on arXiv but was not independently resolved. InferNet - Aggregate profiler fingerprints and their access limits - Full text.

## Who is behind it
UMass Amherst and Rio de Janeiro State University researchers evaluate their own method. No source-specific funding statement established in the inspected sections. The abstract's coarse/high-level language needs qualification: predictive features include named GPU kernels and their timings, not just ordinary fleet telemetry.

## Facts

- The threat model requires a runnable target executable and "access to profiling tools such as nvprof" (§5.1). As of v2, July 7, 2026; original access assumption. This is not passive observation of an inaccessible tenant guest by default. ^f1
- Every baseline architecture is in both train and test sets; random forest reaches 100% test accuracy over 60 PyTorch candidates (Table 5, §6.1). Anchor: "represented in both". Original closed-candidate evaluation, same edition. ^f2
- System features alone yield 61.3% random-forest test accuracy, versus 100% with GPU-kernel features (Table 5). Anchor: "61.3%" (§6.1 discussion). These profiler system features are not a validated NVML-equivalent channel. Original result, same edition. ^f3
- Profile collection uses ten individual zero-input inferences and says "We avoid batch execution" (§5.2). Unknown batch sizes motivate that choice; robustness against batching was not measured. Original protocol, same edition. ^f4
- Best reported cross-GPU Top1 is 71.4%/74.6% between T4 and Quadro RTX8000; cross-framework Top1 is 58.2%/64.1% (Tables 8–9, §7). Anchor: "71.4%" (§7.1 discussion). Both GPUs are Turing. Original transfer tests, same edition. ^f5

## Views

- The authors recommend dummy computation, randomized scheduling and reduced profiler precision (§8). Their rationale is to disturb aggregate kernel counts/timing; adaptive countermeasure success and cost are not experimentally established. ^v1

## Summary
Aggregate profiles can strongly distinguish known implementations when an observer can profile their execution. The candidate pool totals 90 across frameworks, while the principal Table 5 benchmark contains 60. The signal driving near-perfect recognition is kernel identity and execution statistics. Describing it as ordinary provider-visible power/utilization classification would change the access assumption.

Output-layer changes are tested, but an added future architecture is incorporated using labeled profiles. This differs from recognizing a novel architecture without reference data or safely rejecting an unknown workload. Hardware/framework changes produce material accuracy losses; adding examples from both frameworks improves the known-candidate test.

## Key numbers

- 60 PyTorch candidates: 100% with kernels, 61.3% with system features (f2–f3).
- Cross-GPU 71.4%/74.6%; cross-framework 58.2%/64.1% Top1 (f5).

## Methods and limits

Profiler access and executable invocation, labeled candidates, and reference-environment coverage are required. No arbitrary semantic-task inference, deliberate-disguise trial, variable-batching test, unknown-family rejection benchmark or CC-On evaluation. CC-On counters are separately disabled in NVIDIA's production whitepaper; do not transfer InferNet's results to that mode without establishing the same observable features.

## 2026-10-15 — codex-1 — gpt-6 (Codex): bibliography maintenance

**Provenance.** The prescribed helper lookup for `10.1145/3811923` failed: HTTP 404 from doi.org. Title, byline and dates were checked on the [official arXiv page](https://arxiv.org/abs/2304.03388); `bib: page` replaces the previous pending flag. Retraction status remains unknown because the identifier lookup failed. The v2 [document header and byline](https://arxiv.org/html/2304.03388v2) were checked directly: retain its five authors, including Muhammad Taqi Raza, and 2026-07-07 edition date. The abstract metadata lists only four authors and the original 2023 submission date. The listed ACM DOI still fails to resolve through the helper; it remains a page-reported DOI. This pass checks bibliographic identity only; it does not newly validate the note’s empirical findings. ^c1ft20261015-bib

## 2026-10-16 — codex-2 — gpt-6 (Codex): bibliography verification

**Provenance.** Ran the prescribed bib helper on `2304.03388` sequentially. The helper title matches this work. Bibliographic fields now use its output. This check adds no new substantive reading or validation of the existing Facts. The v2 PDF first page was read again: it includes Muhammad Taqi Raza and the O’Brien diacritic, which the helper and abstract-page byline omit. DOI lookup returned HTTP 404; arXiv metadata verification does not independently resolve the journal DOI. The helper’s 2023-04-06 date is the initial submission; the read InferNet v2 is dated 2026-07-07. The earlier v1 has the EZClone title, already recorded above. ^c2ft20261016-bib
