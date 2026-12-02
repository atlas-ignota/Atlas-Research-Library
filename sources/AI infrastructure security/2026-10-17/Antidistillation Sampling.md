---
type: source
kind: paper
title: "Antidistillation Sampling"
author: ["Savani, Yash", "Trockman, Asher", "Feng, Zhili", "Xu, Yixuan Even", "Schwarzschild, Avi", "Robey, Alexander", "Finzi, Marc", "Kolter, J. Zico"]
issued: 2025-04-17
publisher: "arXiv"
arxiv: "2504.13146"
link: "https://arxiv.org/abs/2504.13146"
edition: "arXiv v5, 2025-10-26; NeurIPS 2025"
license: "CC BY 4.0"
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

# Antidistillation Sampling

**Provenance.** Original CMU defence paper, found through the assigned source and citation searches. Read arXiv v5, especially §§3–4 and Appendices A–D. The [NeurIPS 2025 version](https://proceedings.neurips.cc/paper_files/paper/2025/file/aad5e2a483869d9ba3fab491686c3bf2-Paper-Conference.pdf) and [author site](https://antidistillation.com/) are versions of this work, not independent evidence. Bibliography verified with the arXiv helper.

**Who is behind it.** Carnegie Mellon researchers who designed the defence and evaluate it themselves. They frame distillation as an IP and safety vulnerability. Cross-family proxy transfer is an author experiment, not an independent audit.

## Facts

- Main configuration: DeepSeek-R1-Distill-Qwen-7B teacher, Qwen2.5-3B defence proxy, Llama-3.2-3B student; the training/holdout split is the "first 70%" and remaining 30% of benchmark training data (§4.1). Generated-text distillation uses rank-128 LoRA, four epochs, batch 32 and learning rate 0.0005. Absolute query counts are not enumerated here; this is one collected trace per training prompt, rather than persistent collection. Original experiment, as of the 2025-10-26 edition. ^f1
- At the reported GSM8K high-utility operating point, teacher accuracy goes from "90% to 89%" while student accuracy falls from 65% to 56%; temperature sampling at comparable teacher accuracy does not reduce student performance (§4.2; Figure 9). These are illustrative author-reported frontier points, not an adaptive attack result. Original experiment, 2025-10-26. ^f2
- The introduction's MMLU example lowers the distilled student from 52% to "as low as 40%" for a teacher decrease of four percentage points, from 72% to about 68% (§1; Figure 4). The percentages describe accuracy levels and percentage-point changes, not a 4% relative reduction. Original experiment, 2025-10-26. ^f3
- Serving requires "two forward passes on the proxy model" per teacher forward pass (§4.1, Baselines); with the roughly half-sized proxy the authors estimate twice ordinary sampling compute. This is an operation-count estimate, not measured end-user latency. Original implementation account, 2025-10-26. ^f4

## Views

- Savani and colleagues argue that perturbed next-token distributions can poison learning while retaining useful answers, because a local proxy gradient identifies tokens harmful to downstream learning (§3). Their conclusion is a proof of concept, without a guarantee against arbitrary adaptive training or account pooling. ^v1

## Summary

ADS changes the teacher's token distribution using a finite-difference estimate of how a proxy student's downstream loss would change after learning a token. A penalty strength controls the teacher/student accuracy trade-off. The defence targets learning from returned text; attackers do not need logits. Teacher and proxy access are provider-side requirements.

The authors compare against temperature sampling at matched teacher accuracy on GSM8K, MATH and MMLU. They also vary model families, proxy sizes and perturbation baselines. The reported GSM8K example exchanges one teacher accuracy point for nine student points. Serving cost is material: the stated default approximately doubles sampling compute.

The experiments fine-tune collected traces using a fixed pipeline. They do not evaluate repetition removal, learning-value reweighting, repeated querying, prefill changes or distributed collection. Later independent studies below examine some of these omissions and should accompany the original results.

## Key numbers

- GSM8K teacher 90→89%; student 65→56% (§4.2; f2).
- MMLU teacher 72→about 68%; student 52→40% (§1; f3).
- Two additional proxy forward passes; approximately 2× compute (§4.1; f4).

## Methods and limits

Answer accuracy is a limited measure of legitimate-user value; readable rationales, service throughput and downstream workflows need separate measurement. Original absolute query counts are not supplied as a budget table. No multi-account experiment or enforcement test appears in the read edition. Independent follow-ups: [[What Does It Mean to Break a Distillation Defense]] and [[The Distillation Game - Adaptive Evaluations and Efficient Defenses]]. The existing [[Do Defenses Against LLM Extraction Work Across Attacks]] benchmarks another setting.
