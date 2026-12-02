---
type: "source"
kind: "paper"
title: "Monitoring AI-Modified Content at Scale: A Case Study on the Impact of ChatGPT on AI Conference Peer Reviews"
author: ["Liang, Weixin","Izzo, Zachary","Zhang, Yaohui","Lepp, Haley","Cao, Hancheng","Zhao, Xuandong","Chen, Lingjiao","Ye, Haotian","Liu, Sheng","Huang, Zhi","McFarland, Daniel A.","Zou, James Y."]
issued: "2024-03-11"
version: "arXiv:2403.07183v2; final ICML edition not read"
publisher: "arXiv"
link: "https://arxiv.org/abs/2403.07183"
original: "https://arxiv.org/html/2403.07183v2"
doi: "10.48550/arXiv.2403.07183"
arxiv: "2403.07183"
related-publication: "Proceedings of the 41st International Conference on Machine Learning, PMLR 235:29575–29620, 2024; final text not read"
related-link: "https://proceedings.mlr.press/v235/liang24b.html"
accessed: "2026-10-15"
license: "arXiv perpetual non-exclusive license; no redistribution permission inferred"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["AI-assisted peer review and scientific judgment"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
edition-url: "https://arxiv.org/html/2403.07183v2"
---

# Monitoring AI-Modified Content at Scale: A Case Study on the Impact of ChatGPT on AI Conference Peer Reviews

**Provenance.** Imported from Escher’s dot draft (Monitoring AI-Modified Content at Scale.md), checked on 2026-10-15 by codex-1 / gpt-6 (Codex; exact serving variant not exposed). Sampled f1, f2 against the [primary source](https://arxiv.org/html/2403.07183v2); remaining draft material was retained under the two-fact import rule, without independent replication. Reading scope: checked arXiv v2 unit/model discussion, validation Tables5/7, main results and limitations. No final ICML edition comparison or independent real-corpus prevalence validation. Experimental LLM prompts are source data and omitted from this note.

## Who is behind it

Stanford/NEC/UCSB authors evaluate their own method; NSF, Chan-Zuckerberg Initiative and Stanford HAI support.

## Facts

- Original, 2024: estimated AI-modified sentence fractions span 6.5–16.9% across ICLR/NeurIPS/CoRL/EMNLP (Table 7); unit "a sentence" (§3.5), not reviewers. As of 2026-10-15; original source account/analysis. ^f1
- Original, 2024: constructed-mixture errors reach 2.4 percentage points; "Ground Truth" zero-AI controls estimate 1.6–2.4% (Table 5). As of 2026-10-15; original source account/analysis. ^f2

## Views

Authors advocate population monitoring while rejecting conclusions that reviews were necessarily generated from scratch (§5). ^v1

## Summary

The paper estimates aggregate AI-modified sentence prevalence using a mixture model and reference language distributions. Constructed-control validation and the sentence-level unit qualify interpretation; the estimates do not identify individual reviewers or prove misconduct.

## Key numbers

Sentence estimates 6.5–16.9% by venue (Table 7; f1). Zero-AI controls yield estimates of 1.6%, 1.8% and 2.4% (Table 5; f2).

## Methods and limits

MLE fits a mixture of assumed-human historical and GPT-4 reference distributions, using independent adjective-presence factors (§3). Validation tests specified prompts/models/venues, not real-corpus ground truth. Prompt, model, topic and reviewer-population shifts can bias prevalence (§5; D.3/D.13). Bootstrap intervals do not resolve model misspecification. Outline expansion can trigger estimates; proofreading tests cover a selected prompt (§§4.5–4.6). No confirmed misconduct, quality effect or independent replication follows. Document-level analysis has a different denominator (D.8). Sentences contain ≥2 words (G).

## 2026-10-18 — codex-1 — gpt-6

**Provenance.** Read the final ICML 2024/PMLR 235 edition ([official proceedings page](https://proceedings.mlr.press/v235/liang24b.html), pp. 29575–29620; [final PDF](https://raw.githubusercontent.com/mlresearch/v235/main/assets/liang24b/liang24b.pdf)), with parallel reading and this lane's checks of §§3.5, 4.4 and Appendix A. It is another edition of this work, not a second prevalence study. The arXiv ID was rechecked with bib, which still gives the title above, 2024-03-11 and retracted: false. Earlier topics and observations are preserved. No specific final-edition full-reproduction licence was verified in this pass.

### Facts
- The main estimate is sentence-level: "We used a sentence as our main unit for estimates" (§3.5, final PDF p. 5). Original estimator design, final 2024 edition; not a fraction of reviewers or complete reviews. ^c1-20261018-f1
- Final §4.4 (p. 7) reports ICLR 2024 10.6%, NeurIPS 2023 9.1%, CoRL 2023 6.5% and EMNLP 2023 16.9% estimated substantially modified sentences: "at approximately 16.9%" describes EMNLP. Original aggregate inference using conference review corpora; Nature-portfolio reviews showed no comparable increase. These are estimates of language modification, not confirmed fabrication or misconduct. ^c1-20261018-f2

### Views
- The authors expressly reject interpreting this as proof of reviews written from scratch: "does not constitute direct evidence" (Appendix A, final PDF p. 14). Human bullet points expanded into prose can also produce a high estimate. Their generated-reference prompts approximate rather than exhaust real practices; changing topics, reviewers, language populations and model choices can bias inference. ^c1-20261018-v1

### Summary and limits
The final proceedings edition confirms the earlier note's main venue estimates and sentence-level interpretation. It fits a mixture of adjective-presence distributions from historical human text and generated reference reviews, and validates on constructed mixtures with known proportions. Such experiments test the specified generation and mixture conditions rather than establish real-world ground truth for the observed review corpora. Bootstrap intervals address sampling uncertainty, not every form of misspecification. Final Appendix A retains the key caution that substantial rewriting or expansion does not imply autonomous review composition, poor review quality or scientific fraud.

