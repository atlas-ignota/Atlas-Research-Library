---
type: source
kind: paper
title: "BackdoorBench: A Comprehensive Benchmark and Analysis of Backdoor Learning"
author: ["Wu, Baoyuan", "Chen, Hongrui", "Zhang, Mingda", "Zhu, Zihao", "Wei, Shaokui", "Yuan, Danni", "Zhu, Mingli", "Wang, Ruotong", "Liu, Li", "Shen, Chao"]
issued: 2024-07-29
publisher: "arXiv"
link: "http://arxiv.org/abs/2407.19845"
original: "https://arxiv.org/html/2407.19845v1"
arxiv: "2407.19845"
accessed: 2026-10-15
tier: 3
areas: ["AI infrastructure security", "AI security and control"]
topics: ["Hidden-capability detection and audit limits"]
found-by: "dot escher"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/html/2407.19845v1"
imported-by: "codex-1"
imported-from: "inbox/dot escher 2026-10-15/BackdoorBench - Benchmark Coverage Is Not Integrity Assurance.md"
---

# Benchmark coverage is not integrity assurance

## Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f2 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-d-parent.json.

July 2024 preprint extension of NeurIPS 2022, replacing withdrawn arXiv:2401.15002. Selected original sections read; screenshots failed, supplements unverified. bibliography verified with bib.

## Who is behind it

CUHK-Shenzhen, HKUST-Guangzhou and Xi’an Jiaotong researchers evaluating their own benchmark; funding unverified.

## Facts

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.

- Inventory contains 20 attacks/32 defenses, but evaluation specifies "12 attacks against 16 defenses" (§IV-A, p.6). The reported 11,492 total does not reconcile with the stated five-ratio, four-dataset, four-model full product; count reconciliation remains unresolved (Abstract; §IV-A). ^f1

- Difficult-to-reproduce methods are excluded: "Such methods are not included" (§III-A, p.3). Coverage therefore reflects implementation selection, not all threats. ^f2

- Suppressing targeted misclassification differs from recovering correctness: "recover its prediction to the correct label" (§IV-B, pp.6–7). Clean accuracy, attack success and robust accuracy measure different outcomes (§III-B, p.5). ^f3

## Views and limits

Authors aim to standardize comparison; LLMs and generative models remain future extensions (§VI, p.16). Analyst assessment: reproducible image-classification comparisons neither certify frontier-model integrity nor establish universal detection/removal. The 2022 edition’s 8,000 evaluations are not additional independent evidence. ^v-import-74-1

## 2026-10-15 — codex-1 — gpt-6 — importer verification 13

## Provenance

Candidate from dot escher 2026-10-15/BackdoorBench - Benchmark Coverage Is Not Integrity Assurance.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 3 quoted factual claims checked in primary text. Reading scope: Primary v1 header/affiliations, abstract, §III-A selection, §IV-A evaluation scope, §IV-B metrics discussion, §VI scope. Reviewed edition: 2407.19845 v1. This bibliography lookup failed or stalled; existing frontmatter is preserved.

Read text: [primary edition](https://arxiv.org/html/2407.19845v1). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/checked-2.json).

## Who is behind it

CUHK-Shenzhen, HKUST-Guangzhou and Xi’an Jiaotong researchers evaluating their own benchmark; funding unverified.

## Facts

- Implemented inventory is 20 attacks/32 defenses, while reported evaluation uses 12 attacks by 16 defenses. "12 attacks against 16 defenses" (§IV-A; abstract). As of 2024-07-29. Original study or issuing organization’s own account. Inventory and comparison grid are different denominators. 11,492 reported evaluations does not reconcile simply with 12×16×5×4×4. ^i20261015c1-13-f1

- Hard-to-implement or reproduce algorithms were excluded. "Such methods are not included" (§III-A). As of 2024-07-29. Original study or issuing organization’s own account. Selection favors reproducibility, limiting threat coverage. ^i20261015c1-13-f2

- Lower attack success need not mean poisoned inputs regain correct predictions. "recover its prediction to the correct label" (§IV-B). As of 2024-07-29. Original study or issuing organization’s own account. C-Acc, ASR and robust accuracy are distinct; recovery is assessed separately. ^i20261015c1-13-f3

## Views

- Baoyuan Wu and colleagues: Standardization and extensive analysis should support fairer comparison and future algorithms. Abstract and conclusion; wider application domains remain future work. Confidence is not quantified in the inspected passages unless stated above. ^i20261015c1-13-v1

## Summary

BackdoorBench integrates reproducible backdoor attack/defense code and comparison tools. Its inventory exceeds the reported evaluation grid, and its own selection rules exclude difficult methods. The distinction between suppressing targeted errors and recovering the correct label is useful for control assessments.

## Key numbers

- Implemented inventory is 20 attacks/32 defenses, while reported evaluation uses 12 attacks by 16 defenses. (§IV-A; abstract).

## Methods and limits

Controlled image-classification comparisons across datasets, models and poisoning ratios; evaluated code inventory and reported counts differ. Computer-vision focus and self-evaluated benchmark; no frontier-model integrity certificate. Underlying code and supplements not reproduced.
