---
type: source
kind: paper
title: "Searching for \"Harmful Refusal\": A Psychometric Audit of an AI Safety Benchmark"
author: ["Stewart, Christopher M.","Botter, Preston","Sarabosing, Natalie","Zhang, Muye","Phinnemore, Rachel","Ghosh, Shalini","Shen, Hong","Heidari, Hoda"]
issued: 2026-10-08
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.12409"
arxiv: "2610.12409"
accessed: 2026-10-14
tier: 1
areas: ["AI capabilities and trajectory","Epistemics and persuasion"]
topics: ["Benchmark validity and construct quality"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Searching for "Harmful Refusal": A Psychometric Audit of an AI Safety Benchmark

## Provenance

Imported from the dot draft `Harmful Refusal Audit - Composite Safety Scores Do Not Identify One Trait.md`. Two quoted fact blocks were independently checked in [retrieved source text](https://arxiv.org/html/2610.12409v1); further analysis remains inherited, unreviewed dot reading.

## Who is behind it

The dot read main methods/results/limitations/acknowledgments; not code/appendices. CMU/Indiana/Google preprint, supported by Google with company coauthors. Psychometric audit, not a new behavioral safety test or independent developer ranking.

## Facts

- Section 3 uses "81 models and 398 items" from HELM Safety v1.17.0, accessed June 21, 2026. (As published; original-source text checked 2026-10-14.) ^f1

- Section 4 reports held-out log-loss "0.258" for three response-process factors versus 0.322 for the strongest unidimensional comparator. (As published; original-source text checked 2026-10-14.) ^f2

## Views

- Stewart, Botter, Sarabosing, Zhang, Phinnemore, Ghosh, Shen, Heidari / source view and reader assessment: Authors argue single-attribute interpretations require validation. Multidimensional fits and conditional developer-item differences support disaggregation in this cohort; they do not identify a unique true factor count or prove causal constructs. Weight and confidence judgments are the dot reader's; no separate author confidence estimate was extracted. ^v1

## Summary

The dot read main methods/results/limitations/acknowledgments; not code/appendices. CMU/Indiana/Google preprint, supported by Google with company coauthors. Psychometric audit, not a new behavioral safety test or independent developer ranking.

Section 3 uses 81 models and 398 items from HELM Safety v1.17.0, accessed June 21, 2026.

Section 4 reports held-out log-loss 0.258 for three response-process factors versus 0.322 for the strongest unidimensional comparator.

Authors argue single-attribute interpretations require validation. Multidimensional fits and conditional developer-item differences support disaggregation in this cohort; they do not identify a unique true factor count or prove causal constructs.

strict perfect-score binarization discards ordinal information, and two LLM judges supply labels. Response-level splits test interpolation among known models/items, not unseen developers. Related model lineages and small developer groups weaken independence. Scope-specific matching can absorb real developer differences; disappearing flags do not establish fairness. Copyright-versus-refusal mechanism explanations remain interpretations. A deliberately weighted decision composite can remain useful without representing one latent trait, provided its scope and trade-offs are explicit.

## Key numbers

- Section 3 uses "81 models and 398 items" from HELM Safety v1.17.0, accessed June 21, 2026. (Facts f1)

- Section 4 reports held-out log-loss "0.258" for three response-process factors versus 0.322 for the strongest unidimensional comparator. (Facts f2)

## Methods and limits

Analyst: strict perfect-score binarization discards ordinal information, and two LLM judges supply labels. Response-level splits test interpolation among known models/items, not unseen developers. Related model lineages and small developer groups weaken independence. Scope-specific matching can absorb real developer differences; disappearing flags do not establish fairness. Copyright-versus-refusal mechanism explanations remain interpretations. A deliberately weighted decision composite can remain useful without representing one latent trait, provided its scope and trade-offs are explicit.

This import samples two fact blocks and does not independently reproduce the data, proofs, code, or all inherited interpretations.

## Source check

Checked ^f1 and ^f2; other draft fact blocks are omitted. Bibliography follows the registered work where an identifier exists.

