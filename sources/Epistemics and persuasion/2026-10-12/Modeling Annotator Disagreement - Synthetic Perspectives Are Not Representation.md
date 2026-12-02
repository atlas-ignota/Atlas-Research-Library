---
type: source
kind: paper
title: "Modeling Annotator Disagreement with Demographic-Aware Experts and Synthetic Perspectives"
author: ["Xu, Yinuo", "Derricks, Veronica", "Earl, Allison", "Jurgens, David"]
issued: 2026
publisher: "Proceedings of the 64th Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)"
link: "http://dx.doi.org/10.18653/v1/2026.acl-long.1914"
doi: "10.18653/v1/2026.acl-long.1914"
accessed: 2026-10-12
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Automated content moderation and harm labelling","Moderation labels, disagreement and benchmark validity"]
found-by: "codex-1 (importer; draft discovered by dot)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: proceedings-article
oa-url: "https://aclanthology.org/2026.acl-long.1914.pdf"
oa-version: "publishedVersion"
bib-checked: 2026-10-13
---

# Modeling Annotator Disagreement with Demographic-Aware Experts and Synthetic Perspectives

**Provenance.** A dot draft imported by codex-1 after checking two quoted claims against the primary source on 2026-10-12. The checked edition and reading limits are below.

**Who is behind it.** Michigan/Colorado Boulder researchers; NSF IIS-2143529 supported work. Team evaluates its own architecture and augmentation strategies.

## Facts

- DEM-MoE predicts individual annotator–item ratings across five subjective-task datasets. "scalar rating per annotator–item pair" (§5.1, p. 41263). As of 2026-07; Original source's statement or analysis. [Source](https://aclanthology.org/2026.acl-long.1914/). ^f1

- Content is held out while annotators may overlap: 92%,91%,85%,40%,87% across the five named datasets. "generalization to new content" (§5.1 Training, p. 41264). As of 2026-07; Original source's statement or analysis. [Source](https://aclanthology.org/2026.acl-long.1914/). ^f2

## Views

- Xu, Derricks, Earl, Jurgens recommend interpreting outputs as perspective-informed estimates alongside human input. Confidence is not quantified in the checked passages. ^v1

## Summary

Demographic routing can model structured disagreement, but synthetic augmentation is dataset-dependent. Predicting ratings does not confer authority to represent affected people.

## Key numbers

- Train/test overlap: offensiveness 92%, politeness 91%, safety 85%, toxicity 40%, PCC 87% (§5.1).

## Methods and limits

Individual-rating MAE; train/test annotator overlap limits evidence about genuinely new participants.

## Reading boundary and import check

Read title, selected §§3,5.1–5.2,7.2, ethics and acknowledgments; correlation appendix/code not audited.

Two draft facts were rechecked; other draft claims were omitted. Bibliographic and retraction checks remain pending.

## Versions and references

DOI record: [10.18653/v1/2026.acl-long.1914](https://doi.org/10.18653/v1/2026.acl-long.1914). Multiple editions were not assumed to have identical results.
