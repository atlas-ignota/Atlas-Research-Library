---
type: "source"
accessed: "2026-10-18"
areas: ["Epistemics and persuasion"]
topics: ["AI news sourcing and information-ecosystem effects"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "The Rise of AI-Generated Content in Wikipedia"
author: ["Brooks, Creston","Eggert, Samuel","Peskoff, Denis"]
issued: 2024
publisher: "Proceedings of the First Workshop on Advancing Natural Language Processing for Wikipedia"
link: "https://aclanthology.org/2024.wikinlp-1.12/"
doi: "10.18653/v1/2024.wikinlp-1.12"
arxiv: "2410.08044"
license: "CC BY 4.0"
tier: 1
bib: "verified"
---

# The Rise of AI-Generated Content in Wikipedia

**Provenance.** ACL paper, pp. 67-79, read through fetch-source. Found from the assigned question and later papers. DOI metadata verified by bib. [arXiv version](https://arxiv.org/abs/2410.08044) belongs to this work.

**Who is behind it.** Princeton researchers Creston Brooks, Samuel Eggert and Denis Peskoff. Acknowledgments credit Adele Goldberg's funding, Princeton Language and Intelligence computing and NSF CIFellows support for Peskoff. The paper evaluates proprietary GPTZero and open Binoculars; GPTZero's internals are unavailable. This is independent research, not an audit with known generation provenance.

## Facts

- The sample uses new August 2024 articles after "removing articles containing fewer than 100 words" (Table 1, p. 68). English sample: 2,909 contemporary and 2,965 pre-March-2022 articles, confirmed against the table's language/period layout. Original 2024 measurement; not a census of the encyclopedia or all new pages. ^f1
- The authors estimate "4.36% of 2,909 English Wikipedia articles" contain substantial generated content (§5, p. 69). Footnote 3 gives the arithmetic: "5.36% detection rate with 1% FPR." Original detector-based lower-bound estimate for August 2024. The abstract's over-5% headline is the raw flag rate, not this adjusted estimate. ^f2
- GPTZero flags 156 English articles, Binoculars 96, and their overlap is "45 articles" (§5, p. 69). Original detector outputs; thresholds calibrated on historical pages. Inspecting these 45 does not establish ground-truth machine authorship. ^f3
- The authors "do not attempt to estimate the false negative rate" because they lack known AI-generated examples (§4, p. 68). Original methodological statement. Three of the overlapping flags had explicitly documented translation histories (§5.4, p. 70), illustrating a distinct route to machine-like text. ^f4

## Views

- The authors interpret the rise in flags as evidence of growing machine-written contributions and favor continued monitoring. They identify promotion, political viewpoint pushing and writing assistance among possible motivations, but generation attribution remains detector-based. ^v1
- Their lower-bound interpretation depends on comparable historical/current text distributions and stable false-positive behavior. They acknowledge old articles' longer editing histories and poor non-English detector coverage. ^v2

## Summary

This is an early measurement of AI-like text among newly created Wikipedia pages. It compares random subsets of pages in English, French, German and Italian with historical text and calibrates detector thresholds to roughly 1% false positives on the older material. GPTZero and Binoculars produce substantially more contemporary flags.

For English, the raw GPTZero share is 5.36%; subtracting the nominal false-positive rate gives the paper's 4.36% lower-bound estimate. These are different quantities. The paper does not estimate a false-negative rate or calibrate on confirmed contemporary machine-authored Wikipedia pages. Its lower-bound interpretation therefore depends on assumptions about distribution comparability, not merely subtraction.

The authors inspect histories and content of the 45 pages flagged by both tools. Some pages were promotional, politically slanted or later moderated; other histories documented translation or niche writing. These observations support claims about content and moderation, but do not make all 45 verified AI-authorship cases. Nor do they establish an encyclopedia-wide share of machine-written material. The study provides a useful baseline whose detector and sample limitations should travel with every citation.

## Key numbers

2,909 new English articles; 5.36% raw GPTZero flags; 4.36% adjusted estimate; 156/96 detector flags and 45 overlaps (f1-f3).

## Methods and limits

Historical-baseline calibration, two text classifiers and qualitative inspection. Unknown false negatives; proprietary model; high-resource languages only; minimum-length/budget restrictions. Detector disagreement, translation and changes in article polish limit individual accusations and broader prevalence inference. Table 2 quality metrics are not reproduced here because exact alignment was not independently checked against the rendered page.
