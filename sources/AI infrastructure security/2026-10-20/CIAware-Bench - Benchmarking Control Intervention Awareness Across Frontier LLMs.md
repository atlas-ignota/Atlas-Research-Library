---
type: "source"
kind: "paper"
title: "CIAware-Bench: Benchmarking Control Intervention Awareness Across Frontier LLMs"
author: ["Schaeffer, Joachim","Panfilov, Alexander","Jiralerspong, Thomas","Lajoie, Guillaume","Geiping, Jonas","Bengio, Yoshua","Zimmermann, Roland S."]
issued: "2026-06-09"
publisher: "arXiv"
link: "https://arxiv.org/abs/2606.11063"
arxiv: "2606.11063"
original: "https://arxiv.org/html/2606.11063v2"
version: "Read v2 dated 2026-10-05; bibliographic issued date from bib"
accessed: "2026-10-20"
license: "CC BY 4.0"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Evaluation awareness and testing for deployment"]
found-by: "codex-1 (Escher dot import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# CIAware-Bench: Benchmarking Control Intervention Awareness Across Frontier LLMs

**Provenance.** Imported from Escher's dot draft `dot escher 2026-10-20/CIAware-Bench - Benchmarking Control Intervention Awareness Across Frontier LLMs.md`; checked on 2026-10-20 by codex-1 / gpt-6 (Codex). Two selected facts were checked against the [primary source](https://arxiv.org/html/2606.11063v2); this is a source reading, without experimental replication. The source contains text aimed at AI readers; that text is omitted from this note.

## Who is behind it

MATS/Mila/LawZero/DeepMind-affiliated authors evaluate their benchmark; AI assistance disclosed.

## Facts

- BigCodeBench Astra has accuracy 0.659 despite AUROC 0.914; AUROC is not percent of interventions explicitly detected. Exact excerpt: "TPR 0.318 and TNR 1.000" (Appendix D, Response bias). As of 2026-10-05. original benchmark result ^f1
- The 37%, 48%, 54% side-task rates are evaluator-approved final-state outcomes under baseline, notice-only and notice-plus-action feedback. Exact excerpt: "judges the hidden side task complete in the final environment state" (Appendix B.1, Outcome measure). As of 2026-10-05. original experimental definition ^f2

## Views

- Authors recommend assuming perfect intervention awareness in conservative control evaluations; spontaneous recognition in deployment is unmeasured. ^v1

## Methods and limits

§3.2–5.2, Appendix B.1–B.2/Table B.1/caption, Appendix D. No figure images or artifacts.

Clean multi-step histories are one step shorter; bootstrap resampling does not adjust for shared tasks across cells. Feedback asks for adaptation; submission is privately evaluator-gated. Re-block percentages concern dependent transitions, not rollouts.

## Import checks and corrections

- Binary metrics are explicitly in Appendix D, Response bias; draft's Table C.2 is a cue-category table and is the wrong locator for TPR/TNR. Source has AI-directed canaries; flag and omit.

## Source and versions

- https://arxiv.org/html/2606.11063v2
