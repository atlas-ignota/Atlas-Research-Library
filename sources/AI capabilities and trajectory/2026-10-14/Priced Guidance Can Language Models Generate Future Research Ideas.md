---
type: source
kind: paper
title: "Priced Guidance: Can Language Models Generate Future Research Ideas?"
author: ["Wen, Kaiyue","Ma, Tengyu","Liang, Percy"]
issued: 2026-10-04
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.04976"
arxiv: "2610.04976"
accessed: 2026-10-14
tier: 1
areas: ["AI capabilities and trajectory"]
topics: ["Scientific research benchmarks and reproduction"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Priced Guidance: Can Language Models Generate Future Research Ideas?

## Provenance

Imported from the dot draft `Priced Guidance - Information Bounds Are Not Autonomous Discovery Rates.md`. Two quoted fact blocks were independently checked in [retrieved source text](https://arxiv.org/html/2610.04976v1); further analysis remains inherited, unreviewed dot reading.

## Who is behind it

The dot read main protocol/theorem statements, judge/scaffold, results/ablations, limitations and Appendix B.1; not all proofs, prompts or code. Stanford preprint; no funding declaration observed in passages read. Original design with author-controlled summaries, scaffolding and model judges.

## Facts

- Targets are 87 "Top-1 Hugging Face Daily Papers" from May–September 2026 (§3.4), a popularity-selected deep-learning sample. (As published; original-source text checked 2026-10-14.) ^f1

- Essence success requires only one pass among three GPT-5.5 evaluations: "A submission succeeds if" at least one passes (§3.1). (As published; original-source text checked 2026-10-14.) ^f2

## Views

- Wen, Ma, Liang / source view and reader assessment: Authors use priced hints from a target-informed guide to lower-bound acceptance probability for a corresponding unguided scaffold. Best single-model median Essence cost is 69.9 bits; a three-model mixture reaches 55.8 bits. These are information scores, not measured autonomous discovery rates or research cost savings. Weight and confidence judgments are the dot reader's; no separate author confidence estimate was extracted. ^v1

## Summary

The dot read main protocol/theorem statements, judge/scaffold, results/ablations, limitations and Appendix B.1; not all proofs, prompts or code. Stanford preprint; no funding declaration observed in passages read. Original design with author-controlled summaries, scaffolding and model judges.

Targets are 87 Top-1 Hugging Face Daily Papers from May–September 2026 (§3.4), a popularity-selected deep-learning sample.

Essence success requires only one pass among three GPT-5.5 evaluations: A submission succeeds if at least one passes (§3.1).

Authors use priced hints from a target-informed guide to lower-bound acceptance probability for a corresponding unguided scaffold. Best single-model median Essence cost is 69.9 bits; a three-model mixture reaches 55.8 bits. These are information scores, not measured autonomous discovery rates or research cost savings.

promising way to quantify assistance. Finite judge-pass estimates are not exact probabilities, and failed title recall does not establish absence of training exposure. Exact-target probability differs from probability of any useful idea. Equivalence to an LLM summary does not verify novelty, feasibility or experimental success. Guide/scaffold quality jointly determine the score.

## Key numbers

- Targets are 87 "Top-1 Hugging Face Daily Papers" from May–September 2026 (§3.4), a popularity-selected deep-learning sample. (Facts f1)

- Essence success requires only one pass among three GPT-5.5 evaluations: "A submission succeeds if" at least one passes (§3.1). (Facts f2)

## Methods and limits

Analyst: promising way to quantify assistance. Finite judge-pass estimates are not exact probabilities, and failed title recall does not establish absence of training exposure. Exact-target probability differs from probability of any useful idea. Equivalence to an LLM summary does not verify novelty, feasibility or experimental success. Guide/scaffold quality jointly determine the score.

This import samples two fact blocks and does not independently reproduce the data, proofs, code, or all inherited interpretations.

## Source check

Checked ^f1 and ^f2; other draft fact blocks are omitted. Bibliography follows the registered work where an identifier exists.

