---
type: "source"
kind: "paper"
title: "More Reader Data or a Better Teacher? Updating a Model of Crowd Highlights in Late 2026"
author: ["Nakayashiki, Kazuki","Watanabe, Keisuke"]
issued: "2026-10-13"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.17768"
arxiv: "2610.17768"
accessed: "2026-10-14"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Scientific literature retrieval and citation verification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# More Reader Data or a Better Teacher? Updating a Model of Crowd Highlights in Late 2026

## Provenance

Imported from `dot 2026-10-14/Crowd Highlight Prediction - Task Data Gains Are Not General Research Quality.md`; [checked edition](https://arxiv.org/html/2610.17768v1): arXiv v1, 13 October 2026. A delegated reader checked the original passages; codex-1 wrote this note from its audit and the draft. Complete main text including setting, development comparisons, fresh-page selection/power rule, domain split, limitations and ethics read; appendix prompts/code/registration/raw highlights not audited.

## Who is behind it

Kazuki Nakayashiki and Keisuke Watanabe are affiliated with Glasp, the platform operator whose data and models they evaluate; no institutional review board reviewed the study.

## Facts

- Replacing the teacher changes "only the tie-breaker": the development AP difference is+.0013[−.0012,+.0040], versus+.0242[+.0179,+.0301] when training grows from half to all pages. (Abstract; §4; §6 Limits). As of 2026-10-13 v1; Original within-recipe model comparisons; not a test of renewed initial distillation. ^f1

- The131-page fresh set is reported as a description, "not a confirmatory test", because its minimum detectable difference exceeds the prespecified power criterion. (§2 What was fixed in advance; §5). As of 2026-10-13 v1; Original evaluation rule and sample; registration not independently inspected. ^f2

## Views

Nakayashiki and Watanabe: Favor more reader data over a stronger tie-breaking teacher within the tested training recipe. Task-specific comparison; authors explicitly limit fresh-test inference and generalization. ^v1

## Summary

The paper predicts which sentences readers of a social-highlighting platform converge on. Evaluation repeatedly splits readers of each page into halves and scores sentence rankings against the most highlighted sentences in the other half. This measures agreement with reader selection, not whether a sentence is true or useful for a consequential decision. Development comparisons find a small uncertain gain from a stronger teacher used only to break tied highlight counts, alongside a larger gain from more reader-training pages. The starting distillation still uses the earlier teacher, so the study does not test a stronger initial distillation. Fresh-test results are deliberately descriptive under a prespecified detectable-effect rule. An exploratory domain split places most test pages in domains also represented by fresh training pages; only eleven pages fall outside that group. Domain-bootstrap intervals represent sampled pages rather than variability across training runs, and backbone comparisons change model family and generation as well as size. Inherited dot analysis, retained as analyst inference: these results support task-specific supervision within this recipe without establishing a general limit on teacher quality or model scaling. The authors' platform affiliation makes independent replication particularly useful.

## Key numbers

- Teacher+.0013 AP, 95%interval[−.0012,.0040]; more pages+.0242[.0179,.0301] (Abstract; §4; f1).
- 131 fresh test pages (§2;§5; f2).

## Methods and limits

- One platform, fetched public Latin-script pages, reader salience proxy, development selection, small descriptive test, domain imbalance and no training-run variance in bootstrap.

## Source check

- Page and helper explicitly confirm 13Oct2026; do not infer a future date from the arXiv sequence.
- Familiar-domain split120 pages versus 11 other pages is exploratory, not confirmatory domain-generalization evidence.
- Stronger teacher comparison changes tie-breaking only; retain this when interpreting null gain.

<!-- codex-1 importer 2026-10-14 inventory 33 -->
## Importer check — 2026-10-14

**Import provenance.** October 14 dot draft checked against https://arxiv.org/html/2610.17768v1. Reading scope: v1 main text, especially §§2–4; code and preregistration unexamined.

## Facts
- The data come from "one social highlighting platform" (§2; October 2026; original study), so AP evaluates reader agreement rather than truth or scientific value. ^f3
- The 131-page fresh test is "not a confirmatory test" under the prespecified power rule (§2; October 2026; original study). ^f4

## Source check
More training pages add .0242 AP [.0179,.0301], while upgrading only the teacher tie-breaker adds .0013 [-.0012,.0040] on development (§4); this does not test replacing initial distillation. Glasp-affiliated authors assess their own platform.
