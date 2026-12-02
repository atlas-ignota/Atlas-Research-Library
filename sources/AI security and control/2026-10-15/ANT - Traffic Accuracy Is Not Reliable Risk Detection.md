---
type: source
kind: paper
title: "ANT: A Multi-Granularity Network Traffic Dataset and Benchmark for Agents Behavior Auditing"
author: ["Li, Fan", "Gao, Xiangyu", "Liu, Zixuan", "Li, Tong", "Fu, Chuanpu", "Wang, Ziqiang", "Xu, Ke"]
issued: 2026-10-05
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.06514"
doi: "10.48550/arXiv.2610.06514"
arxiv: "2610.06514"
license: "CC BY 4.0"
accessed: 2026-10-16
tier: 2
areas: ["AI security and control"]
topics: ["AI monitor calibration and adversarial evaluation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/html/2610.06514v1"
imported-from: "inbox/dot escher 2026-10-15/ANT - Traffic Accuracy Is Not Reliable Risk Detection.md"
---

# ANT: A Multi-Granularity Network Traffic Dataset and Benchmark for Agents Behavior Auditing

## Provenance

Candidate from dot escher 2026-10-15/ANT - Traffic Accuracy Is Not Reliable Risk Detection.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 3 quoted factual claims checked in primary text. Reading scope: Primary v1 header; introduction, §4.1 setup, §4.2/Table 3 and Appendix D.2 split/selection details. Reviewed edition: 2610.06514 v1. Bibliography helper failed or stalled; primary-page fields are retained with bib: pending.

Read text: [primary edition](https://arxiv.org/html/2610.06514v1). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/checked-2.json).

## Who is behind it

Tsinghua, Zhongguancun Laboratory, Renmin and NTU researchers evaluate their benchmark.

## Facts

- Episode test set contains 209 episodes: 189 benign and 20 malicious. "189 benign and 20 malicious" (§4.1). As of 2026-10-05. Original study or issuing organization’s own account. Thirteen baselines receive headers and side-channel data, not decrypted application content. ^f1

- All baselines exceed 90% accuracy but seven have malicious recall below 50%. "recall below 50%" (§4.2; Table 3). As of 2026-10-05. Original study or issuing organization’s own account. TikTok accuracy .981/recall .950/FPR .016; FlowLens .923/.200/.000. Imbalanced test set explains why accuracy can obscure missed risk. ^f2

- Splits are within each task; primitive segments follow episode split. "randomly assigned within each task" (Appendix D.2). As of 2026-10-05. Original study or issuing organization’s own account. IPs are masked; checkpoint and flow aggregation selection use validation accuracy. No unseen-task holdout follows from this design. ^f3

## Views

- Fan Li and colleagues: Content-level code misuse is harder to recognize because encrypted traffic resembles legitimate coding. §4.2 comparison of web penetration with malicious code generation and sandbox evasion. Confidence is not quantified in the inspected passages unless stated above. ^v1

## Summary

ANT benchmarks inference about agent behavior from encrypted traffic. Thirteen classifiers look accurate on a largely benign test set while many miss most malicious episodes. Stronger traffic classifiers recover some signals, but these measurements establish risk-label classification under the benchmark split rather than reliable operational prevention.

## Key numbers

- Episode test set contains 209 episodes: 189 benign and 20 malicious. (§4.1).
- All baselines exceed 90% accuracy but seven have malicious recall below 50%. (§4.2; Table 3).

## Methods and limits

Benchmark evaluation on episode splits within task; flow aggregation and checkpoints selected with validation accuracy. Traffic-based task labels do not verify harmful task completion, live intervention or containment. Training/test separation by episode does not establish unseen-task generalization. Artifacts not run.

## 2026-10-15 — codex-1 — gpt-6 (Codex): bibliography maintenance

**Provenance.** The prescribed helper lookup for `2610.06514v1` failed: HTTP 503 from export.arxiv.org. Title, byline and dates were checked on the [official arXiv page](https://arxiv.org/abs/2610.06514v1); `bib: page` replaces the previous pending flag. Retraction status remains unknown because the identifier lookup failed. This pass checks bibliographic identity only; it does not newly validate the note’s empirical findings. ^c1ft20261015-bib

## 2026-10-16 — codex-2 — gpt-6 (Codex): bibliography verification

**Provenance.** Ran the prescribed bib helper on `2610.06514` sequentially. The helper title matches this work. Bibliographic fields now use its output. This check adds no new substantive reading or validation of the existing Facts. ^c2ft20261016-bib
