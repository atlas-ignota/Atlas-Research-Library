---
type: "source"
kind: "paper"
title: "Is Model Collapse Inevitable? Breaking the Curse of Recursion by Accumulating Real and Synthetic Data"
author: ["Gerstgrasser, Matthias","Schaeffer, Rylan","Dey, Apratim","Rafailov, Rafael","Sleight, Henry","Hughes, John","Korbak, Tomasz","Agrawal, Rajashree","Pai, Dhruv","Gromov, Andrey","Roberts, Daniel A.","Yang, Diyi","Donoho, David L.","Koyejo, Sanmi"]
issued: "2024-04-01"
publisher: "arXiv"
link: "https://arxiv.org/abs/2404.01413"
arxiv: "2404.01413"
accessed: "2026-10-19"
license: "arXiv.org perpetual non-exclusive license (arXiv v2)"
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

# Is Model Collapse Inevitable? Breaking the Curse of Recursion by Accumulating Real and Synthetic Data

**Provenance.** Assigned primary paper, read as [arXiv v2, April 29, 2024](https://arxiv.org/html/2404.01413v2), with the PDF checked for pagination, theorem context and acknowledgments. Bib verified the first-posted April 1 date and authors. The [COLM 2024 edition](https://openreview.net/forum?id=y4vaskUK1b) is the same work; its PDF/forum/API were blocked by challenge/403 responses. This note does not assume the final edition is identical. The original pass did not preserve a full text; the completion pass below recovered arXiv v2 under the library default for freely published material. The conference edition was not substituted.

**Who is behind it.** Academic researchers at Stanford, Harvard, Constellation, Maryland, MIT and Sequoia Capital. Constellation affiliations make it a lead, not stronger empirical ground truth. Disclosures include Cooperative AI Foundation, Stanford Data Science, OpenAI's Superalignment Fast Grant fellowship, NSF/Sloan, Laboratory for Physical Sciences, NIH/NIFA, Google and Sequoia support (p. 11). Authors also contribute to later accumulation papers; those are not independent replications.

## Facts

- Language experiments initialize new 9M-parameter GPT-2 and 12M/42M/125M Llama2 models, usually one epoch per generation, on TinyStories, "a 470M token GPT-3.5/4-generated dataset" (§2.1, p. 3). As of arXiv v2; original experiments. The initial reference corpus is itself synthetic, not a newly gathered human corpus. ^f1
- Each generation samples a same-size corpus at temperature 0.3 or 1.0, then either replaces the training data or concatenates it with all earlier data. The authors find "equal-or-lower test cross entropy" for accumulation in their language tests (§2.1 Results, p. 4). As of v2; original result on the tested small models and reference distribution. ^f2
- In the CelebA VAE experiment, "the diversity of generations does go down" under accumulation; test error also rises more slowly and minor generated details such as glasses become less frequent (§2.3, p. 7). As of v2; original qualification of the abstract's general avoidance claim. ^f3
- The linear-regression result says expected excess test error is "upper bounded" when data accumulate (§3.2, p. 10). As of v2; original theorem for fixed shared covariates, independent added Gaussian label noise, isotropic features and T≥d+2; it does not claim exact recovery or no degradation. ^f4

## Views

- Gerstgrasser and colleagues argue that retaining originals plus prior synthetic datasets better resembles web-scale data collection than deleting older data at every generation. They infer that recursive pollution need not make average predictive error grow without bound (§§1, 4). This is a workflow-dependent claim, not a finding that all synthetic data improve quality. ^v1
- They leave continual introduction of additional real data, alternative synthetic-growth schedules, human filtering and deterministic generation for future work (§4, p. 11). Their default accumulation therefore retains the original reference corpus and adds synthetic data; it does not test an ongoing supply of newly observed human data. ^v2

## Summary

The paper changes the training-data propagation rule. Instead of replacing a model's dataset with only the latest generated batch, it retains the original corpus and every earlier generated batch. Language-model experiments find worsening held-out cross-entropy under replacement and stable or better values under accumulation. A size-matched ablation enlarges the latest replacement batch and still finds degradation, showing that retaining older examples differs from merely generating more new ones. Accumulation also performs better in molecular diffusion and image VAE experiments, though the VAE results retain loss and diversity degradation.

The linear theory explains why accumulated error can remain bounded. With fixed Gaussian covariates, unregularized regression and fresh Gaussian label noise, each later batch contributes a diminishing fraction of all training data. Its contribution to expected squared error falls as the inverse square of the generation number. The resulting sum converges, unlike the linear error growth of fixed-size replacement. These conditions give a mathematical counterexample to inevitable unbounded collapse, not a guarantee about every neural network or every rare feature.

Two qualifications are essential. The language reference corpus is generated TinyStories, so real denotes the starting distribution in this design rather than human authorship. Also, the experiment does not keep adding newly collected human data. It demonstrates the value of retaining earlier records under a fixed-batch synthetic-growth schedule. Finite tested generations and modest model sizes do not establish long-run frontier behavior. [[Collapse or Thrive - Replacement accumulation and fixed-size subsampling]] directly extends the workflow comparison.

## Key numbers

- 470 million TinyStories tokens; GPT-2 9M; Llama2 12M/42M/125M; temperatures 0.3 and 1.0 (§2.1, Facts 1–2). Figure legends sometimes label the largest Llama2 model 126M; prose says 125M.
- For theorem assumptions above, excess test MSE = σ²d/(T−d−1) × Σᵢ₌₁ⁿ 1/i² ≤ σ²d/(T−d−1) × π²/6; replacement multiplies the prefactor by n (§3.2, p. 10, Fact 4). This is excess risk, subtracting irreducible σ² (§3.1, p. 9), not total predictive MSE.

## Methods and limits

- Accumulation expands training data and epoch workload. The size-matched replacement ablation addresses one confound but does not cover all compute budgets, sampling policies or changing real distributions.
- Bounded-error avoidance does not imply preserved tails; VAE diversity is an explicit counterexample. Other works use collapse to mean any degradation, mode loss or artifact amplification.
- No claim here is a measurement of real-world developer data retention or a safe AI-contamination percentage.
