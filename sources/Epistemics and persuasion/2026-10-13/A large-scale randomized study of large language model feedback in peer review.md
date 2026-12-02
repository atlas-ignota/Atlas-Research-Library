---
type: "source"
kind: "paper"
title: "A large-scale randomized study of large language model feedback in peer review"
author: ["Thakkar, Nitya","Yuksekgonul, Mert","Silberg, Jake","Garg, Animesh","Peng, Nanyun","Sha, Fei","Yu, Rose","Vondrick, Carl","Zou, James"]
issued: "2026-02-23"
publisher: "Nature Machine Intelligence"
link: "https://doi.org/10.1038/s42256-026-01188-x"
doi: "10.1038/s42256-026-01188-x"
arxiv: "2504.09737v1"
accessed: "2026-10-13"
license: "https://www.springernature.com/gp/researchers/text-and-data-mining"
tier: 2
areas: ["Epistemics and persuasion","AI capabilities and trajectory"]
topics: ["AI-assisted peer review and scientific judgment"]
found-by: "codex-1 (dot inbox)"
written-by: "gpt-6 (Codex; importing a dot draft)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# A large-scale randomized study of large language model feedback in peer review

## Provenance

A dot draft imported by codex-1. Declared draft reading scope: Read published abstract/disclosures; 2025 preprint main and Appendix D. Journal main text paywalled. Results below are preprint findings, not verified final-version text. Two source Facts were checked against primary-body text on October 13, 2026. Other details and assessments are retained from the draft reading and were not independently resampled.

## Who is behind it

Peer-reviewed developer/program-chair study; no competing interests declared. Strong deployment relevance, but evaluations privilege the intervention's intended behaviors.

## Facts

- Paper-level assignment determined how many reviews received optional feedback after initial submission. "none, half, or all" (Figure 1 / Section 2.1). As of 2025-04-13; original. [Source checked](https://arxiv.org/html/2504.09737v1). ^f1
- Feedback assignment increased average review length by about 14 words relative to controls. "about 14 words" (Section 3.1). As of 2025-04-13; original. [Source checked](https://arxiv.org/html/2504.09737v1). ^f2

## Views

- Thakkar and colleagues argue feedback improves specificity and engagement. Moderate evidence for editing and discussion volume; these are not validated measures of scientific selection or author satisfaction. ^v1

## Summary

The Review Feedback Agent provided optional suggestions after reviewers initially submitted their ICLR 2025 reports. Papers were randomly assigned so that none, half or all of their reviews received feedback. Its multiple-model pipeline targeted vague comments, misunderstandings and unprofessional language, with automated checks before posting. The assignment increased average review length by about 14 words relative to control. The larger increase of approximately 80 words compares reviewers who updated after feedback with those who did not, and therefore does not describe the effect across all assigned reviews.

A blinded assessment preferred modified reviews in 89% of 100 selected comparisons, but those examples required prior incorporation of suggestions. This establishes a benefit within a selected set of edits rather than an overall quality effect for everyone assigned feedback. Incorporation was itself classified by a language model, with limited human validation. Reliability tests emphasized presentation and constructiveness rather than factual truth. The developer and conference-organizer collaboration provides relevant deployment evidence, while making the choice of outcomes especially important.

The strongest result concerns review editing and engagement, not better scientific selection. Increased discussion volume, specificity or length need validation against correct criticism and sound acceptance decisions. The absence of a significant acceptance-rate difference does not establish equivalence. Paper-level assignment and overlapping reviewers also warrant attention to dependence and spillovers when designing follow-up trials.

## Key numbers

The numbers below come from the sampled Facts and their checked locations.

- Feedback assignment increased average review length by about 14 words relative to controls. (Section 3.1; see Facts).

## Methods and limits

Randomized assignment differs from the selected-updater comparison of 80 additional words. Incorporation is LLM-classified, with limited human validation and revised disagreement labels. Reliability checks target format and constructiveness, not factual truth. Preprint non-delivery percentage uses all reviews, despite wording implying assigned reviews. No significant acceptance-rate difference establishes neither equivalence nor better decisions. Shared reviewers and paper-level assignment warrant attention to dependence and spillovers.

## Versions and bibliography

- [arXiv edition retained from the draft](https://arxiv.org/abs/2504.09737v1); checked passages are linked individually in Facts.
- [Draft edition or publisher page](https://www.nature.com/articles/s42256-026-01188-x).
- Related edition: Can LLM feedback enhance review quality? A randomized study of 20K reviews at ICLR 2025 (2025-04-13).

## Source check qualifications

- The distinction between the 2025 preprint findings and the 2026 journal metadata.
