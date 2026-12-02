---
type: "source"
kind: "paper"
title: "Hardware and Software Platform Inference"
author: ["Zhang, Cheng","Foerster, Hanna","Mullins, Robert D.","Zhao, Yiren","Shumailov, Ilia"]
issued: "2024-11-07"
publisher: "arXiv"
link: "http://arxiv.org/abs/2411.05197"
doi: "10.48550/arXiv.2411.05197"
arxiv: "2411.05197"
accessed: "2026-10-19"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["AI infrastructure security"]
topics: ["AI workload verification and covert compute"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Hardware and Software Platform Inference

**Provenance.** Imported from the dot draft `dot escher 2026-10-19/Hardware and Software Platform Inference.md`; two or more factual claims were checked against the original source by a reading sub-agent, and cached quotations were rechecked by the importing writer where local text was available. Inspected edition: arXiv v2 HTML, dated July 2 2025; draft also gives ICML/PMLR edition. The initial prescribed bibliography lookup failed with HTTP 429/503; a serial retry later in this run succeeded.

**Who is behind it.** Zhang and Zhao at Imperial computing; Foerster and Mullins at Cambridge computer science; Shumailov at Google DeepMind. Authors introduce and evaluate their own inference approach.

## Facts

- White-box mixed GPU/arithmetic/kernel classification has 18 labels and 83.9% overall accuracy; 256 requests. Exact excerpt: "classification task with 18 unique labels" (Table 2 caption and 5.1 narrative). As of 2025-07-02 v2. Original experiment. ^f1
- Language-model method samples top-256 logits and combines four responses for each SVM sample, rather than relying on text output alone. Exact excerpt: "we sample the top-256 logits of each generated" (Appendix B.2). As of 2025-07-02 v2. Original experiment protocol. ^f2
- Transferability across held-out models ranges from 22.7% to 60.3%, with 25% chance. Exact excerpt: "between 22.7% and 60.3%" (5.3, language-model transferability narrative). As of 2025-07-02 v2. Original experiment; stated in prose so no table alignment inference. ^f3

## Views

- Zhang and colleagues present platform inference as a way to identify hardware/software execution characteristics. Their cross-model results also demonstrate substantial transfer limitations (§5.3). ^v1

## Summary

The study examines whether numerical behavior can reveal execution-platform differences. The checked experiment includes a multi-class white-box setting, while the language-model method uses selected logits and multiple responses as classifier inputs. Those access assumptions are more demanding than access only to ordinary generated text. Held-out-model transfer performance varies widely and can fall below the stated chance baseline, so accuracy from a matched experimental setting cannot be treated as a universal hardware audit. The paper’s arXiv revision and ICML/PMLR publication are recorded as versions of the same work. This import checked the methods, a caption and narrative results, plus the publication metadata, but did not reproduce the classifier, audit code or test current cloud-provider interfaces. The evidence bears on the feasibility and limits of independent platform checks, rather than proving a reliable present way to verify every claimed deployment configuration.

## Key numbers

- White-box mixed GPU/arithmetic/kernel classification has 18 labels and 83.9% overall accuracy; 256 requests. (see [[#^f1]]).
- Language-model method samples top-256 logits and combines four responses for each SVM sample, rather than relying on text output alone. (see [[#^f2]]).
- Transferability across held-out models ranges from 22.7% to 60.3%, with 25% chance. (see [[#^f3]]).

## Methods and limits

Read title/bylines/license, methods passage and original Table 2 caption/narrative plus transferability passage. No code inspection, replication, or current-provider capability verification. Detailed Table 6/vision results not independently checked here.

## Source and versions

- https://arxiv.org/html/2411.05197v2
- https://proceedings.mlr.press/v267/zhang25u.html
