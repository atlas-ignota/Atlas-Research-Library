---
type: "source"
kind: "paper"
title: "Peer Influence across Heterogeneous AI Models"
author: ["Laustsen, Frida Nøhr","Petersen, Marie Haahr","Popa, Victoria","Flint, Ariel","Pastor-Satorras, Romualdo","Baronchelli, Andrea","Aiello, Luca Maria"]
issued: "2026-10-02"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.03095"
arxiv: "2610.03095"
accessed: "2026-10-13"
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Reliability of multi-agent AI teams","Validity of AI behavioural and social evaluations"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Peer Influence across Heterogeneous AI Models

**Provenance.** Imported the dot draft from inbox/dot 2026-10-13. A delegated reader checked two primary-source passages in this session; the importer reviewed the returned evidence and wrote this note. Read v1 header, affiliations/funding, abstract, experimental setup, selected size/heterogeneity results, discussion and influence/match-case methods. Code, figure images, full sensitivity ledger and underlying prior studies not independently audited. The source contains experimental text aimed at AI models; that text is omitted. Editions/copies: [arXiv edition](https://arxiv.org/html/2610.03095v1); [arXiv edition](https://arxiv.org/abs/2610.03095).

**Who is behind it.** Academic authors affiliated with IT University of Copenhagen, University of Pisa, City St George's University of London and Universitat Politècnica de Catalunya. Acknowledgments list EU MINGLE, Carlsberg COCOONS and Spanish/Catalan support. Quantized-model laboratory study; no independent deployment validation read.

## Facts

- Seven open-weight models all use this quantization; all experiments repeat each sample M=10. Experimental setup uses three binary language-understanding datasets. Exact excerpt: "4-bit bitsandbytes quantized versions" ([section 2.3](https://arxiv.org/html/2610.03095v1)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f1
- Each eligible opposing-label match configuration receives equal weight. Homogeneous disagreement is restricted to cases with mixed initial labels; empirical frequencies are unequal. Exact excerpt: "macro-average across cases" ([section 5.2](https://arxiv.org/html/2610.03095v1)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f2

## Views

- Laustsen and colleagues argue that model mix is a first-order system-design choice because interacting behavior cannot be inferred reliably from isolated model properties. No quantitative confidence level was stated in the passages examined. ^v1
- Checker assessment: an opinion shift can improve or worsen correctness; direct task-specific evaluation is needed before interpreting susceptibility as a safety failure. This is an importer inference. ^v2

## Summary

This preprint examines how one language model changes another's judgment after a dissenting answer and explanation. Seven open-weight, four-bit-quantized models perform three binary text-classification tasks. Initially the judge and peer answer independently; the judge then receives both outputs and repeats its decision. Ten repetitions estimate shifts in label probabilities, separating influence toward the peer from backfire that reinforces the judge's original preference. Standalone consistency means repeating the same answer in isolation, rather than correctness or calibrated confidence. The results show that this consistency and model size do not reliably predict interaction behavior. Heterogeneity raises susceptibility for some pairings and lowers it for others, so actual combinations require evaluation.

The estimator also defines a particular sampling target. Opposing-label combinations are grouped into match cases and macro-averaged with equal case weights, even though some occur more often. Homogeneous pairs can disagree only on items with mixed initial outputs. Consequently, comparisons between homogeneous and heterogeneous systems do not directly estimate deployment-wide reversal frequencies. Influence itself is also distinct from error: the authors separately report classification F1, with harder tasks often benefiting and sentiment generally worsening. The inferential target is controlled single-exchange influence under tested pairings, tasks and sampling settings. Quantization, selected models and the absence of multi-round or open-ended workflows limit broader ensemble-reliability claims.

## Key numbers

- Seven open-weight models all use this quantization; all experiments repeat each sample M=10. Experimental setup uses three binary language-understanding datasets. (section 2.3; see Facts.)

## Methods and limits

Two-stage judge/peer decision protocol, seven open-weight quantized models, three binary tasks and M=10 repetitions. Separate positive influence/backfire metrics; opposing-label configurations upsampled where necessary and macro-averaged equally.

## Source check

The two sampled draft quotations held. Only the checked fact passages are retained as fact blocks; unsampled draft quotations are not promoted. Read v1 header, affiliations/funding, abstract, experimental setup, selected size/heterogeneity results, discussion and influence/match-case methods. Code, figure images, full sensitivity ledger and underlying prior studies not independently audited. A subsequent helper retry verified the bibliography and retraction status. Its first-publication date is kept separate from the edition read in the cited passages.

- Section 4 verifies single-turn message exchanges, mostly improved sarcasm performance and generally worsened sentiment F1. Do not call the macro-average a naturally occurring deployment reversal probability.
- Primary section 2.3 specifies Llama-3.3-70B; the introduction informally says Llama 72B. Avoid importing the latter model-size inconsistency.
- Appendices include model-directed experimental prompts. Do not reproduce them as instructions; flag their presence if describing provenance.
