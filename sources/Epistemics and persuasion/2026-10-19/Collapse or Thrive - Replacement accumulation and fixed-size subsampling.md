---
type: "source"
kind: "paper"
title: "Collapse or Thrive? Perils and Promises of Synthetic Data in a Self-Generating World"
author: ["Kazdan, Joshua","Schaeffer, Rylan","Dey, Apratim","Gerstgrasser, Matthias","Rafailov, Rafael","Donoho, David L.","Koyejo, Sanmi"]
issued: "2024-10-22"
publisher: "arXiv"
link: "https://arxiv.org/abs/2410.16713"
arxiv: "2410.16713"
accessed: "2026-10-19"
license: "https://creativecommons.org/licenses/by/4.0/ (PMLR publisher-standard license for the final edition)"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Synthetic data recursion and model collapse"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Collapse or Thrive? Perils and Promises of Synthetic Data in a Self-Generating World

**Provenance.** Direct follow-on to Gerstgrasser, found through the position paper's references and read in its [final ICML 2025 / PMLR edition](https://proceedings.mlr.press/v267/kazdan25a.html), including the main experimental descriptions and limits. Bib verifies the arXiv first-posting metadata in frontmatter; the final edition is PMLR 267:29469–29494 (2025), with internal PDF pages 1–26. These are versions of one work. Full text: Collapse or Thrive - Replacement accumulation and fixed-size subsampling - Full text.

**Who is behind it.** Stanford Statistics and Computer Science authors; several coauthored the earlier accumulation paper. This is a direct extension by an overlapping team rather than an independent replication. The final PDF's acknowledgments remain redacted for double-blind review (p. 9), so this edition does not disclose funding; earlier papers' funders are not imported here.

## Facts

- Replacement uses originals only initially: "real data are only used at the very first iteration" (Introduction, p. 2). Full accumulation retains originals plus all generated batches; the third workflow keeps the same pool but the training sample's size stays constant. As of the final 2025 paper; original comparison design. It does not require fresh human records each generation. ^f1
- Supervised fine-tuning uses Gemma 2 models and the HelpSteer2 reference dataset. The replacement corpus stays approximately 12,500 examples while full accumulation grows by that amount each generation: "the amount of data for replace is constant ∼ 12.5K" (§2.3, p. 7). As of the final experiment; original methods, not a web-content sample. ^f2
- In the five tested task families, the authors report that "test losses on real data typically plateau for both accumulate-subsample and accumulate", with subsampling at higher loss than full accumulation and lower loss than replacement (§3, p. 7). As of those finite experiments; original results. Constant training-set size is their compute-budget proxy, not a measured constant-FLOP design. ^f3
- Kernel-density estimation qualifies the general claim: "test losses may diverge (although very slowly) even under accumulate" for the out-of-box method; sufficient care in bandwidth selection changes that outcome (§2.2, p. 5). As of the final paper; original model-specific qualification. ^f4
- A separate Gemma 2 2B mixing experiment generates 100,000 completions and discards those over 512 tokens, "leaving 55,000 usable samples" (§4, p. 7). As of the experiment; original methods. This tests dataset size/composition, not successive real-data collection or a universal safe synthetic percentage. ^f5

## Views

- Kazdan and colleagues interpret these results as routes to containing catastrophic collapse: retain older records, or at least draw from the retained pool. They accept that performance can worsen and then plateau. Their larger forecast depends on treating accumulation as a plausible model of future data use (Introduction; Discussion, pp. 2, 8). ^v1
- They argue that synthetic additions can help when original data are scarce and harm when originals are plentiful (§4; Figure 5). This is a context-specific result; its crossover is not a universal limit for synthetic training data. ^v2

## Summary

This paper tests how training workflows change recursive degradation, moving beyond the earlier choice between complete replacement and unrestricted growth. It compares fitting from the latest batch, fitting from the whole retained pool, and fitting from a fixed-size subsample of that pool. The third case preserves records while constraining each generation's training-set size. Across Gaussian estimation, kernel density estimation, language-model fine-tuning, linear regression and language-model pretraining, its loss generally falls between the other two and often plateaus.

The paper treats collapse as deterioration toward uselessness, so this result permits meaningful quality loss. Full accumulation is also conditional: kernel density estimates with a naïve fixed bandwidth can drift slowly, requiring an appropriate bandwidth schedule. Language fine-tuning uses an instruction-following reference corpus and Gemma models; it does not measure frontier pretraining or the actual future web. A separate mixture experiment asks when adding generated examples helps or hurts, emphasizing interaction with the amount of original data.

The practical contribution is a further distinction between retention of records and how much of that retained pool a training run actually uses. Keeping the initial dataset and all synthetic generations does not entail that the original fraction remains constant or that new human observations arrive. Conversely, stable average loss is compatible with deterioration from the initial baseline. This is a particularly useful companion to [[Is Model Collapse Inevitable - Accumulation versus replacement]] and the Nature paper's accumulated-pool supplement.

## Key numbers

- Three workflows and five task families in the fixed-size-subsampling comparison (§3; Fact 3).
- Approximately 12,500 original/generated examples per fine-tuning generation; separate mix experiment 100,000 generated completions → 55,000 after the 512-token filter (Facts 2, 5).

## Methods and limits

- No observed production failure or private developer corpus is audited. Retention and effective training-sample coverage are distinct.
- The original-data fraction tends to zero asymptotically; it remains positive in every finite retained-pool generation. Abstract language saying it eventually becomes zero should not be read literally at finite time.
- Kernel bandwidth selection, model initialization and sampling choices matter. This run read the main paper and relevant appendix discussion, without independently rederiving the proofs or digitizing figures.
- The [PMLR publication agreement](https://proceedings.mlr.press/pmlr-license-agreement.html) grants CC BY 4.0 as the publisher standard. The article PDF prints author copyright, not a separate explicit CC notice; the full-text provenance states this basis.
