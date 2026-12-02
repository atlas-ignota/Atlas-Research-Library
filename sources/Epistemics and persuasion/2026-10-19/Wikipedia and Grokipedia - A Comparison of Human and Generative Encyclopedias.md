---
type: "source"
kind: "paper"
title: "Wikipedia and Grokipedia: A Comparison of Human and Generative Encyclopedias"
author: ["Hadad, Ortal","Loru, Edoardo","Nudo, Jacopo","Bonetti, Anita","Cinelli, Matteo","Quattrociocchi, Walter"]
issued: "2026-02-05"
publisher: "arXiv"
link: "https://arxiv.org/abs/2602.05519"
arxiv: "2602.05519"
tier: 2
bib: "verified"
license: "https://creativecommons.org/licenses/by/4.0/"
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["Grokipedia sourcing, framing and correction"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Wikipedia and Grokipedia: A Comparison of Human and Generative Encyclopedias

**Provenance.** Sapienza-led preprint found by scholarly search and citations. Read v1 HTML main text and methods; bib verified. The methods reproduce prompts addressed to AI systems; these are research data, were not followed, and are not reproduced in this note.

**Who is behind it.** Authors list Sapienza University of Rome departments in computer science, engineering, and communication/social research. The study takes a structural and framing perspective; it explicitly does not evaluate factual correctness or ideological intent. Preprint status limits the evidentiary standing of its operational measures.

## Facts

- Original collection, 29 October–2 November 2025: "874,955 downloaded pages" from a sitemap of 876,250 URLs; approximately 5% displayed only a missing-page message and were excluded (Methods, Data collection). Corpus version: Grokipedia v0.1. ^f1

- Original edit collection, 27 October–24 November 2025: "13,116 proposed edits" from 4,506 authors across 4,730 pages (Methods, Data collection). Comparison of editor communities used 845 shared pages receiving at least two edits on each platform (Results, Editing dynamics). Proposed edits are not necessarily implemented edits. ^f2

- Original narrative analysis: 185 US-politics, 150 geopolitics and 60 conspiracy-topic page pairs, selected from highly visited pages (Narrative Network Structure; Methods). The authors report "more than 75% of actors" near the origin of cross-platform evaluative differences (Narrative Network Structure). ^f3

- Original lead-framing analysis, launch-era corpus: after the 500-character filter, 170 / 145 / 59 pairs remained in the three domains; laudatory-framing correlations were 0.47 / 0.65 / 0.54 and conflict-framing correlations 0.41 / 0.65 / 0.47 (Evaluative Framing). The authors observe "localized shifts" rather than wholesale narrative restructuring (Conclusions). ^f4

## Views

- Hadad and colleagues argue that generative mediation selects which pages to include and rewrite while retaining much narrative structure. They identify more praise and less controversy in some Grokipedia leads for Trump-associated actors, but do not infer company intent or persuasive effects. ^v1

## Summary

The paper broadens evaluation beyond a single bias score. Logistic models associate inclusion with page visibility and activity; greater documentation and editorial disagreement predict rewriting. The authors then compare edit participation, actor–relation narrative networks and sentence-level lead framing. Most network structure is shared, and overall framing scores correlate. Particular politically salient pages differ.

A consequential modeling choice is treating the presence of the Wikipedia CC footer as indicating a page was not rewritten. This is a proxy, not a textual test of unchanged content: the Cornell study finds attribution and textual copying do not align perfectly. The short observation period also captures an initial editing rollout, rather than a mature stable community. The narrative subset is selected for visibility and topic. Automated extraction and LLM annotation can introduce their own errors, so its results describe operationally measured structure and language, not correctness.

## Key numbers

- 874,955 downloaded pages; about 5% excluded as empty (Methods).
- 13,116 proposed edits; 4,506 authors; 4,730 pages (Methods).
- Narrative pairs 185 / 150 / 60; lead-framing pairs 170 / 145 / 59 (Results).

## Methods and limits

Read main text and methods; supplementary tables were not independently transcribed. Snapshot dates differ across components: January 2025 popularity, November 2025 citation/revision dumps, and 29 November top-page snapshot. AMR networks and LLM sentence labels are proxies. The paper does not measure accuracy, persuasion or ideological intent.
