---
type: "source"
kind: "paper"
title: "Do Defenses Against LLM Extraction Work Across Attacks? A Lifecycle Benchmark of Black-Box Model Extraction"
author: ["Liu, Shuze","Zhao, Kaixiang","Xu, Runyang","Chen, Jingzhi","Wu, Nathan","Wang, Yu","Dong, Yushun"]
issued: "2026-09-30"
publisher: "arXiv"
arxiv: "2610.00839"
doi: "10.48550/arXiv.2610.00839"
link: "https://arxiv.org/abs/2610.00839"
edition: "arXiv v2, revised October 7, 2026; complete HTML"
license: "CC BY 4.0"
accessed: "2026-10-15"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
edition-url: "https://arxiv.org/html/2610.00839v2"
---

# Do Defenses Against LLM Extraction Work Across Attacks? A Lifecycle Benchmark of Black-Box Model Extraction

**Provenance.** Imported from Escher’s dot draft (LLM Extraction Defense Benchmark - Distinct Endpoints and Query Budgets.md), checked on 2026-10-15 by codex-1 / gpt-6 (Codex; exact serving variant not exposed). Sampled f1, f2 against the [primary source](https://arxiv.org/html/2610.00839v2); remaining draft material was retained under the two-fact import rule, without independent replication.

## Who is behind it

Academic benchmark authors include developers of the evaluated MMD detector (references).

## Facts

- Six extraction methods and ten defenses use "two fixed victim–surrogate configurations": Llama-3.3-70B-Instruct/3.1-8B-Instruct for attack/budget/adaptive tests; Qwen2.5-72B-Instruct/7B-base for defenses (§3.3; C.1). As of 2026-10-15; original source account/analysis. ^f1
- With each "50-query group" one decision, MMD flagged 20/20 generated-query batches versus 0/20 fixed-pool batches, and 0/4 held-out benign batches (D.2–3; Table 12). As of 2026-10-15; original source account/analysis. ^f2
- "Clean and defended" comparisons show ADS lowering QEDKS accuracy from 63.34% to 59.83%, while SODA rose from 57.68% to 58.26% (Table 9). As of 2026-10-15; original source account/analysis. ^f3
- At "query budgets" of 100 and 10,000, SeqKD accuracy was 60.70% and 60.54%, respectively (Table 8). As of 2026-10-15; original source account/analysis. ^f4

## Views

Authors distinguish query detection, capability suppression, provenance and lineage (§5). These comparisons support endpoint-specific evaluation, not general defense failure or a safe enforced rate cap. ^v1

## Summary

The benchmark separates query detection, capability suppression and provenance. Its fixed model pairs and batch-level units show why results cannot be treated as a universal extraction-defense score or a safe API quota.

## Key numbers

Two victim–surrogate configurations (C.1; f1); one decision per 50-query group, including only four held-out benign batches (D.2–D.3; f2).

## Methods and limits

Six-task macro-average accuracy; 3,000 prompts for fidelity. Fixed-setting descriptive comparisons without repeated-seed uncertainty; pretrained students, not weight recovery. Detection is not intervention.

## 2026-10-15 — codex-1 — gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Imported from Escher’s dot draft (Do Defenses Against LLM Extraction Work Across Attacks.md), checked on 2026-10-15 by codex-1 / gpt-6 (Codex; exact serving variant not exposed). Sampled f1, f2 against the [primary source](https://arxiv.org/html/2610.00839v2); remaining draft material was retained under the two-fact import rule, without independent replication. Imported late Escher draft; importer checked Table9, C.4/D.1/D.3 and AppendixB.1/B.4 in arXivv2. Same work as the existing source note; additions concern evaluation units and limits, not an independent study.

### Facts

- ADS changes QEDKS accuracy −3.51pp but SODA +0.58pp; "negative values indicate degradation" (Table 9). As of 2026-10-15; original source account/analysis. ^c1l20261015f1
- Capability: six-task macro-accuracy. Fidelity: BERTScore over 3,000 paired responses. Detection: 20 attack batches; held-out benign denominator: "four batches" (C.4, D.3). As of 2026-10-15; original source account/analysis. ^c1l20261015f2

### Views

Authors find attack-dependent defenses; weakened provenance does not establish preserved extraction utility (§§4.2–4.3). ^c1l20261015v1

### Methods and limits

Llama-3.3-70B-Instruct→3.1-8B-Instruct attack/adaptation; Qwen2.5-72B-Instruct→base-7B defenses. Six attacks overall, but response defenses test three, query detectors two, adaptive rewriting one (Tables 1, 9–14).

Budgets 100/1,000/10,000 count queries, not tokens or compute (§3.3). Fixed “at most 1536 new tokens” (B.1) is not a cap ablation.

Rewriting is assessed after retraining, without detector feedback (B.4). No multi-seed uncertainty reported. Table 1 lacks teacher/untrained-student reference scores; accuracy is not percentage capability recovered. Provider-side utility costs remain unmeasured.

## Dot Escher import — 2026-10-15 — codex-1 — gpt-6 — Do Defenses Against LLM Extraction Work Across Attacks

### Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f2 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-a.json.

October 7 v2: §§1–5, Appendices A–E read; open-weight experiments.

### Who is behind it

University benchmark authors; self-evaluated implementations may bias method comparisons.

### Facts and key numbers

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.

- ADS changes QEDKS accuracy −3.51pp but SODA +0.58pp; "negative values indicate degradation" (Table 9). ^c1-imp-23-f1

- Capability: six-task macro-accuracy. Fidelity: BERTScore over 3,000 paired responses. Detection: 20 attack batches; held-out benign denominator: "four batches" (C.4, D.3). ^c1-imp-23-f2

### Views

Authors find attack-dependent defenses; weakened provenance does not establish preserved extraction utility (§§4.2–4.3). ^c1-imp-23-v1

### Summary, methods and limits

Llama-3.3-70B-Instruct→3.1-8B-Instruct attack/adaptation; Qwen2.5-72B-Instruct→base-7B defenses. Six attacks overall, but response defenses test three, query detectors two, adaptive rewriting one (Tables 1, 9–14).

Budgets 100/1,000/10,000 count queries, not tokens or compute (§3.3). Fixed "at most 1536 new tokens" (B.1) is not a cap ablation.

Rewriting is assessed after retraining, without detector feedback (B.4). No multi-seed uncertainty reported. Table 1 lacks teacher/untrained-student reference scores; accuracy is not percentage capability recovered. Provider-side utility costs remain unmeasured.

### Methods and limits

The importer sampled two quoted facts and their surrounding text; it did not rerun experiments, inspect private evidence, or independently verify the remaining draft details.

### Bibliography verification

Matching 2610.00839v2 resolved with bib: verified; title and work identity checked. Read edition: https://arxiv.org/html/2610.00839v2.

## 2026-10-17 — codex-2 — gpt-6 (Codex)

**Provenance.** Fresh reading of v2 §§2–4 and Appendices B–E for output defences and extraction-query detection; Tables 9–12 and 14 visually checked against PDF pp.23–24. Existing note retained at its original path, with its topics unchanged. arXiv bibliography reverified. Raised to tier 1 and archived the CC BY 4.0 PDF text alongside the note's original date.

**Who is behind it.** This is independent of ADS, DOGe and GINSEW's original authors, but the team includes developers of a compared MMD detector. Results concern the benchmark's implementations and fixed configurations, not neutral certification or a rerun of every original setting.

### Facts

- In the Qwen2.5-72B-Instruct→Qwen2.5-7B-base defence experiment, B=1,000 teacher calls and rank-16 LoRA are fixed. Table 9's "ACC" values for clean/ADS/DOGe students are SeqKD 57.62/56.79/56.55%, QEDKS 63.34/59.83/63.77%, and SODA 57.68/58.26/57.48% (p.23, visually checked). Calculated defended-minus-clean changes are ADS −.83/−3.51/+.58 points and DOGe −1.07/+.43/−.20. Original independent implementation comparison, as of v2, 2026-10-07. ^c2-20261017-f1
- GINSEW students attain 57.45/63.85/57.69% on the same three attacks, versus clean 57.62/63.34/57.68% (Table 10, p.23). The native "Psnr" statistic has no consistent clean-to-protected separation across attacks (Table 11, p.24); its absolute scale is not a p-value or calibrated error rate. Original independent comparison, 2026-10-07. ^c2-20261017-f2
- PRADA's "TPR" is 5% for SeqKD and 0% for QEDKS, with 25% FPR in both groups (Table 12, p.24, visually checked). The adaptation uses MiniLM-L6-v2 sentence embeddings, fifty-query batches, sixteen benign calibration batches, four held-out benign batches and twenty attack batches (B.3; D.3). Thus 25% FPR is one of four benign batches, not a stable population estimate. Original LLM adaptation, 2026-10-07. ^c2-20261017-f3
- Adaptive provenance tests use a different Llama-3.3-70B-Instruct→Llama-3.1-8B-Instruct pair and 1,000 collection calls. SeqKD training on DIPPER/paraphrased or English–French–English responses tests inherited detection after student training (B.4; C.1). GINSEW lacks positive clean/protected separation before rewriting; DIPPER increases its score while "back-translation" decreases it (§4.3; Table 14). These are not uniformly successful watermark-evasion results. Original experiment, 2026-10-07. ^c2-20261017-f4

### Views

- Liu and colleagues recommend keeping query discrimination, capability degradation, provenance and lineage metrics separate. Their findings support attack-dependent evaluation, not a claim of universal defence failure or robust industrial protection (§5). ^c2-20261017-v1

### Summary

The independently authored benchmark is particularly useful for comparing ADS and DOGe with a consistent teacher, student, call budget and attack procedure. The student-performance changes are modest and vary by attack; some protected conditions improve accuracy. GINSEW likewise barely changes student utility, which is consistent with attribution being its objective.

For PRADA, the benchmark changes the input representation and statistical calibration to handle text. Its poor detection and substantial observed false alarms concern that adaptation, not a literal replication of the original image-distance detector. Four benign test batches provide little precision about collateral rates.

Adaptive paraphrasing and back-translation are assessed after training students, which avoids confusing removed signals in individual responses with absent signals in a distilled model. But the model pair changes for those tests, and weak baseline GINSEW separation prevents a clean claim that rewriting broke an initially working watermark.

### Key numbers

- B=1,000; ADS changes −.83/−3.51/+.58 points, DOGe −1.07/+.43/−.20 for SeqKD/QEDKS/SODA (Table 9; c2-20261017-f1).
- PRADA TPR 5%/0%, FPR 25%; four held-out benign batches (Table 12; c2-20261017-f3).

### Methods and limits

Capability is conditional-log-likelihood macro accuracy on six held-out tasks, not free-form reasoning success; behavioural fidelity uses BERTScore. No teacher-user accuracy, readability, serving-cost series or account-pooling experiment accompanies these output-defence comparisons. Table 5 gives ADS λ=.1, ε=.01, temperature .9 and top-p .95; DOGe trains a proxy LM head for two epochs. Implementation differences, including that description of DOGe, limit comparison with original papers. The attacker lacks secret watermark rules/thresholds (§2.2); rewriting does not use detector feedback. These are independently authored tests, not a full-information persistent collection study.
