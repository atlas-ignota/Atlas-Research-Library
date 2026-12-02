---
type: "source"
kind: "paper"
title: "Auditing Black-Box LLM APIs with a Rank-Based Uniformity Test"
author: ["Zhu, Xiaoyuan","Ye, Yaowen","Qiu, Tianyi","Zhu, Hanlin","Tan, Sijun","Mannan, Ajraf","Michala, Jonathan","Popa, Raluca Ada","Neiswanger, Willie"]
issued: "2025-06-08"
publisher: "arXiv"
link: "https://arxiv.org/abs/2506.06975"
arxiv: "2506.06975"
original: "https://arxiv.org/html/2506.06975v5"
version: "Read v5 dated 2026-04-09; bibliographic issued date from bib"
accessed: "2026-10-20"
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["LLM fingerprinting, watermarking and lineage attribution"]
found-by: "codex-1 (Escher dot import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Auditing Black-Box LLM APIs with a Rank-Based Uniformity Test

**Provenance.** Imported from Escher's dot draft `dot escher 2026-10-20/Auditing Black-Box LLM APIs with a Rank-Based Uniformity Test.md`; checked on 2026-10-20 by codex-1 / gpt-6 (Codex). Two selected facts were checked against the [primary source](https://arxiv.org/html/2506.06975v5); this is a source reading, without experimental replication.

## Who is behind it

USC/Berkeley/Peking researchers evaluate their own method. Read methods, evaluation tables, limitations and selected appendices; figures, code and replication unverified.

## Facts

- Each trial queries the target once and reference 100 times per prompt: 100 target queries and 10,000 local generations. Exact excerpt: "Each trial samples 100 prompts." (§5.1, Test procedures, RUT). As of 2026-04-09. original evaluation procedure ^f1
- The authors have not empirically validated RUT against a fully informed adversary. Exact excerpt: "not empirically validated effectiveness of RUT" (§6, Limitations and Future Work). As of 2026-04-09. original evaluation limitation ^f2

- RUT statistical-power AUC is 0.049 for both evaluated 8-bit Gemma and Mistral substitutions. This integrates power over substitution rates and is not a classifier ROC-AUC; structured HTML row/column labels were checked in the reading. Exact excerpt: "Gemma–8bit" (§5.2, Table 2a, Model rows Gemma–8bit/Mistral–8bit, RUT column). As of 2026-04-09. Original author evaluation; not independently replicated here. ^f3

- Restoring a missing leading whitespace changes the comparison method's reported MMD score from 1.0 to 0.211. The source calls this a score; formatting mismatch is evidence of serving differences, not by itself of altered weights. Exact excerpt: "the MMD score drops to 0.211" (§5.7, whitespace mismatch discussion). As of 2026-04-09. Original author evaluation; not independently replicated here. ^f4

## Views

- Authors present RUT as a more query-efficient behavioral equality test, while explicitly leaving resistance to fully informed adversaries unvalidated. ^v1

## Summary

RUT compares API completions with a locally accessible authentic reference model, using reference logits to score responses and a rank-uniformity test. Each evaluation trial uses 100 target queries and 10,000 reference generations; power is estimated with 500 Monte Carlo trials at 5% significance (§5.1). The reported AUC integrates power over substitution rate, rather than describing a classifier ROC. Table 2a gives RUT AUC 0.049 for both 8-bit Gemma and Mistral; HTML rows/columns were directly checked. A leading-whitespace mismatch changes the comparator's reported MMD score from 1.0 to 0.211 after correction (§5.7). Behavior can differ for serving reasons without establishing substituted weights.

## Methods and limits

§3, §4.1, §5.1–5.2, §5.7, §6. Table 2a inspected as HTML cells; no code/replication.

Requires authentic local reference access and matched decoding. Fully informed adversaries untested. The draft mathematical criticism was not retained because its derivation was not independently checked.

## Import checks and corrections

- Statistical-power AUC is distinct from classifier ROC-AUC. Omitted the unchecked finite-reference mathematical criticism.

## Source and versions

- https://arxiv.org/html/2506.06975v5
