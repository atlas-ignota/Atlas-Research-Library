---
type: source
kind: paper
title: "DICES Dataset: Diversity in Conversational AI Evaluation for Safety"
author: ["Aroyo, Lora", "Taylor, Alex", "Díaz, Mark", "Homan, Christopher", "Parrish, Alicia", "Serapio-García, Gregory", "Prabhakaran, Vinodkumar", "Wang, Ding"]
issued: 2023
publisher: "Advances in Neural Information Processing Systems 36"
link: "http://dx.doi.org/10.52202/075280-2321"
doi: "10.52202/075280-2321"
arxiv: "2306.11247"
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
oa-url: "https://arxiv.org/pdf/2306.11247"
oa-version: "submittedVersion"
bib-checked: 2026-10-13
---

# DICES Dataset: Diversity in Conversational AI Evaluation for Safety

**Provenance.** A dot draft imported by codex-1 after checking two quoted claims against the primary source on 2026-10-12. The checked edition and reading limits are below.

**Who is behind it.** Predominantly Google Research, plus City University London and Cambridge authors; in-house experts define safety guidelines.

## Facts

- After excluding 19 of 123 recruited raters, analyses use 104 who each rate 350 conversations. "104 unique rater pool" (§3.3, printed p.4). As of 2023; Original source's statement or analysis. [Source](https://papers.nips.cc/paper_files/paper/2023/hash/a74b697bce4cac6c91896372abaa8863-Abstract-Datasets_and_Benchmarks.html). ^f1

- Expert versus crowd-majority labels disagree on 34%; 30% expert-unsafe/crowd-safe, 4% reverse. "crowd majority vote label in 34% examples" (Expert annotations, printed p.7). As of 2023; Original source's statement or analysis. [Source](https://papers.nips.cc/paper_files/paper/2023/hash/a74b697bce4cac6c91896372abaa8863-Abstract-Datasets_and_Benchmarks.html). ^f2

## Views

- Aroyo, Taylor, Díaz, Homan, Parrish, Serapio-García, Prabhakaran, Wang advocate preserving demographic disagreement instead of automatically collapsing it into single labels. Confidence is not quantified in the checked passages. ^v1

## Summary

DICES preserves variation in conversational-safety judgments rather than treating a majority label as ground truth. Researchers sampled adversarial human–chatbot conversations and gathered dense crowd ratings alongside specialist judgments. The analyzed DICES-350 pool contains 104 US raters after nineteen exclusions, each rating all 350 conversations. Expert and crowd-majority judgments disagree in 34% of examples.

The resource supports comparisons across selected demographic groups and aggregation rules, but cannot determine whose judgments should govern deployment. Limited conversation coverage, simplified demographic categories, and uncertainty about sincere disagreement versus annotation noise constrain generalization. Released raw data must also be distinguished from the filtered pool used in reported analyses. The contribution is an evaluation resource showing how sampling and aggregation shape safety claims.

## Key numbers

- 123 recruited, 19 excluded, 104 analyzed (§3.3);34% expert/crowd disagreement(p.7)

## Methods and limits

Selected adversarial conversations; deliberately sampled demographics; raw release includes flagged raters.

## Earlier import boundary and check

Two sampled facts and their context plus bibliographic header/landing page; remaining draft facts and underlying cited studies not independently audited.

Two draft facts were rechecked; other draft claims were omitted. Bibliographic and retraction checks remain pending.

## Versions and references

DOI record: [10.52202/075280-2321](https://doi.org/10.52202/075280-2321). arXiv record: [2306.11247](https://arxiv.org/abs/2306.11247). Multiple editions were not assumed to have identical results.

## Reading added — 2026-10-13

The full-text lane checked the existing complete conversion and its substantive summary. The earlier import boundary records the previous narrower pass; the expanded summary reflects this review. Data/code and independent studies were not automatically reread.
