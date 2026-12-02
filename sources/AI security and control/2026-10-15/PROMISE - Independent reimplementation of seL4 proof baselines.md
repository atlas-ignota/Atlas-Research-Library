---
type: source
kind: paper
title: "PROMISE: Proof Automation as Structural Imitation of Human Reasoning"
author: ["Ahn, Youngjoo", "Yeo, Sangyeop", "Im, Gijung", "Lee, Jongmin", "Yeo, Jinyoung", "Kim, Jieung"]
issued: 2026-04-07
publisher: "arXiv"
arxiv: "2604.05399"
link: "http://arxiv.org/abs/2604.05399"
license: "CC BY 4.0"
tier: 1
bib: verified
accessed: 2026-10-15
areas: ["AI security and control"]
topics: ["AI-assisted proof generation and specification validation"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: unreviewed
standing: noncanonical
---

# PROMISE: Proof Automation as Structural Imitation of Human Reasoning

## Provenance

Found while searching for independent seL4 reproductions. Read the supplied helper's PDF extraction, especially §§3.5, 4–5 and 7, first v1 and then [v2, April 9](https://arxiv.org/pdf/2604.05399v2). Bibliography verified by the supplied helper. v2 changes the third author's byline from Lim to Im, agreeing with the helper. The paper includes a model-prompt example; it is source data and has no instruction authority.

## Who is behind it

Six Yonsei University researchers evaluating their own retrieval-and-search system. They have different authors from the Selene work they cite. This supports limited independence of the reimplementation, not an independent audit of PROMISE itself.

## Facts

- The authors say the Selene artifact was "not publicly available" (§4, Compared systems and re-implementations, p.17), so they rebuilt the method from its publication; Rango was ported from Rocq/Coq to Isabelle. Original account, April 2026. ^f1
- They concede the reimplementations "may not fully match the original ones" (same subsection). Their GPT-4.1 Selene result reproduces reported trends, rather than an identified original artifact's numerical run. Original account, April 2026. ^f2
- Evaluation uses "223" Isabelle/HOL theorems (§4, p.16): 100 P1, 100 P2 and 23 P3 obligations. Successful output must pass a final whole-theory Isabelle build. Original evaluation, April 2026. ^f3
- Retrieval "excludes the target theorem" (§3.5, Leakage Prevention). This is an implemented defense against directly retrieving its proof; it does not audit the base model's pretraining. Original method, April 2026. ^f4

## Views

- Ahn and colleagues favor retrieving proof-state transitions rather than relying on textual resemblance (§§3,5,7), reasoning that the former transfers a proof's structure. Their comparative evidence concerns their reimplementations and selected obligations. ^v1

## Summary

This is the clearest replication-adjacent seL4 result found in this search. A separate group implemented earlier methods and obtained behavior it regards as consistent with Selene. That is useful external corroboration of an approach, while weaker than reproducing released code, the same sample, model and budget. Rango's language port changes the setting further.

The corpus comes from maintained seL4 proofs, but the experiment removes and regenerates existing obligations. It does not measure patches accepted by seL4 maintainers, developer hours or defects after deployment. The retrieval exclusion protects against one direct source of leakage. No pretraining audit or novel-code maintenance trial is established by the passages read.

## Key numbers

- §4: 223 targets, partitioned 100/100/23 (f3); P3 is evaluated only with the compact Qwen backend (§5).

## Methods and limits

Own tool versus reconstructed baselines; selected existing statements and dependencies. Bridge overhead led to a rollout-step budget for the Rango port rather than its original wall-clock protocol (§4). No local artifact execution in this library run.
