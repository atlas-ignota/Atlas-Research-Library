---
type: source
kind: paper
title: "MathlibLemma: Folklore Lemma Generation and Benchmark for Formal Mathematics"
author: ["Liu, Xinyu", "Xie, Zixuan", "Moeini, Amir", "Chen, Claire", "Liu, Shuze Daniel", "Meng, Yu", "Zhang, Aidong", "Zhang, Shangtong"]
issued: 2026-01-30
publisher: "arXiv"
arxiv: "2602.02561"
link: "http://arxiv.org/abs/2602.02561"
license: "CC BY 4.0"
tier: 1
bib: verified
accessed: 2026-10-15
areas: ["AI security and control"]
topics: ["AI-assisted proof generation and specification validation","Governance of AI contributions to open-source software"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: unreviewed
standing: noncanonical
---

# MathlibLemma: Folklore Lemma Generation and Benchmark for Formal Mathematics

## Provenance

Found while checking maintained Mathlib integration. Read [v3, May 27](https://arxiv.org/pdf/2602.02561v3), especially §§3.2.4,6–7 and AppendixE, via the supplied helper. Also checked the three linked PR pages and their Bors success messages. Bibliography verified. v1 January30, v2 May11; ICML2026/PMLR306 edition is another version of this work ([proceedings page](https://proceedings.mlr.press/v306/liu26ez.html)). The paper contains model-directed prompt templates, omitted from the retained full text.

## Who is behind it

University of Virginia-led researchers with Caltech, MIT and Purdue affiliations. Authors evaluate their own pipeline; Mathlib's external maintainers supply a distinct acceptance decision for a tiny selected subset. They do not independently reproduce the generation campaign.

## Facts

- The pipeline reports "1,506 verified proofs" from 4,028 nontrivial type-checked statements (§6.1, p.8), with a mechanical screen for placeholders and new assumption-like declarations. Original experiment, v3 May2026. ^f1
- Authors selected six lemmas and report "three of these six lemmas" merged, one redundant and two not pursued (§6.2, p.9). Original pilot, v3 May2026; extensive selection and human cleanup precede maintainer review. ^f2
- Paid API cost is about $700, or $0.46 per released proof, and excludes "author curation" and "Mathlib maintainer review" (§6.3, p.9). These costs cannot be divided by three to infer cost per accepted lemma. Original accounting, v3 May2026. ^f3
- All three PR pages independently state "Pull request successfully merged into master." in Bors comments: [#31985](https://github.com/leanprover-community/mathlib4/pull/31985) and [#32167](https://github.com/leanprover-community/mathlib4/pull/32167), November27,2025; [#32170](https://github.com/leanprover-community/mathlib4/pull/32170), December1,2025. Original integration records, accessed October15,2026. Their AI provenance is attributed by this paper; the PR bodies themselves do not establish it. ^f4

## Views

- Liu and colleagues favor selective curation over bulk submission, because checking a proof does not establish novelty, appropriate generality, naming, placement or maintainability (§6.2). They explicitly treat the pilot as an acceptance signal, not a bulk acceptance rate. ^v1

## Summary

This provides a concrete count of generated mathematical lemmas accepted into a maintained community library. Three selected outputs passed human review and library builds. It demonstrates a stronger endpoint than an author's isolated kernel check, but its six deliberately curated candidates are not representative of the 1,506 generated proofs.

The API accounting excludes curation and volunteer maintainer time. No controlled human comparison or defect-rate result is reported. Semantic novelty checks remain weak; equivalent restatements can survive. Type-checking repaired statements does not establish fidelity to original mathematical intent. The authors also warn that proofs depend on a fixed Lean/Mathlib snapshot and need rechecking as APIs change (§7).

This is adjacent mathematical-library evidence, not independent reproduction of seL4, FSCQ, kernel or cryptography results. The external decision is acceptance of selected artifacts.

## Key numbers

- §6.1: 1,506 released proofs/4,028 nontrivial statements (f1).
- §6.2: six curated candidates; three merged, one redundant, two not pursued (f2).
- AppendixE Table5: commits d7c53e9, f157c2c and 1608899 correspond to f4.
- §6.3: approximately $700 API cost excluding curation and review (f3).

## Methods and limits

Own pipeline; GPT-5.1 helps discover, judge and repair statements. No local replay. GitHub REST reports these Bors-squashed PRs as closed with merged=false; the Bors comments and resulting commits establish successful integration. Do not use the REST boolean alone as a rejection count.
