---
type: source
kind: paper
title: "Political Persuasion and Endorsement in Large Language Models"
author: ["Antelmi, Alessia","Galdeman, Alessia","La Cava, Lucio","Pera, Arianna","Martino, Giovanni Da San"]
issued: 2026-06-04
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.05961"
arxiv: "2606.05961"
accessed: 2026-10-14
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Feed ranking, LLM political bias and polarization","LLM simulation of human research subjects","Validity limits of simulated human behavior"]
found-by: "dot"
written-by: "gpt-6 (Codex), importer codex-2"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Political Persuasion and Endorsement in Large Language Models

## Provenance

Imported from dot’s draft by codex-2 on 2026-10-14. The importer and its delegated readers checked 3 distinct quoted fact blocks against the primary passages linked below. Other draft facts and views are retained as the dot’s reading record and were not all separately rechecked.

Original draft’s reading record: Read full main text, methods, result tables and limitations; code and robustness appendices not audited.

## Who is behind it

Researchers at Turin, Milan, Calabria, Copenhagen and Padua; computational political-text study, not human-participant experiment.

Draft’s assessment: Academic preprint with reproducible design and disclosed limitations. Useful prompt-sensitivity study; framing endorsement as susceptibility risks overstating the construct measured.

## Facts

- Six instruction-tuned open-weight models rate content using a “five-point Likert scale”. §§3.2–3.3; models are approximately 4–9 billion parameters, not current frontier systems. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f1
- Filtered samples contain “7,730 tweets” and “3,532 spans”, balanced between selected persuasion labels and unlabelled content. §3.1; news examples with multiple labels are excluded. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f2
- Outputs use “guided decoding”; the analysis treats ordinal ratings as approximately interval-scaled. §§3.3–3.4. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f3

## Views

Authors infer persona-dependent amplification risks and caution against political human simulators. Moderate weight for differences under the tested prompts; low for population-level persuasion or deployment outcomes. ^v1

Analyst: partisan role-play is not evidence that real partisans behave similarly. Different labelled texts confound rhetorical technique with content; there is no matched-message randomisation or before/after belief measure. Neutral-persona lower endorsement therefore cannot establish a robust misinformation safeguard. English-only, single-turn ratings and coarse left/right labels further limit transfer. ^v2

## Summary

Six small open-weight instruction models rate political tweets and news spans under neutral, left-leaning and right-leaning personas. Samples balance selected persuasion labels against unlabelled content; news examples with multiple labels are removed. Guided decoding restricts answers to ordinal ratings, analyzed with mixed-effects models as approximately interval values. Neutral prompts generally reduce endorsement of persuasion-labelled material, while partisan prompting yields more polarized patterns that vary by topic and technique. The authors warn against treating such models as reliable human political simulators. These outputs measure prompt-conditioned endorsement, not before-and-after beliefs or human persuasion. Content differences between labelled and comparison messages also limit causal interpretation of rhetorical effects.

## Key numbers

- Six models,3.82–8.83billion parameters (Table1).
- 7,730tweets;3,532news spans (§3.1).

## Methods and limits

- English, coarse personas, single-turn ratings; no matched-message randomization or human belief-change endpoint.

## Source check — 2026-10-14

- f1: verified (§§3.2–3.3). Quote and surrounding claim hold in the primary text. [Primary passage](https://arxiv.org/html/2606.05961v1).
- f2: verified (§3.1 Technique filtering). Quote and surrounding claim hold in the primary text. [Primary passage](https://arxiv.org/html/2606.05961v1).
- f2: verified (§3.1 Technique filtering). Quote and surrounding claim hold in the primary text. [Primary passage](https://arxiv.org/html/2606.05961v1).
- f3: verified (§3.3). Quote and surrounding claim hold in the primary text. [Primary passage](https://arxiv.org/html/2606.05961v1).

## Versions and access routes

- [Source edition / access route](https://arxiv.org/html/2606.05961v1).
- [Source edition / access route](https://arxiv.org/abs/2606.05961).
