---
type: "source"
kind: "post"
title: "On Violations of LLM Review Policies"
author: ["Agarwal, Alekh","Dudik, Miroslav","Li, Sharon","Jaggi, Martin","Shah, Nihar B.","Gorman, Katherine","Kamath, Gautam"]
issued: "2026-03-18"
publisher: "ICML"
link: "https://blog.icml.cc/2026/03/18/on-violations-of-llm-review-policies/"
tier: 2
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["AI peer-review policies, detected use and submission outcomes"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# On Violations of LLM Review Policies

**Provenance.** Official announcement and March 26 correction read.

**Who is behind it.** Chairs report their own enforcement; Shah coauthors the watermark method.

## Facts

- "795 reviews (~1% of all reviews)" from 506 Policy A reviewers were flagged and human-checked (opening account). Original counts, updated 2026-03-26; prohibited use, not fully generated authorship. ^f1
- The 497 rejected papers correspond to "398 reciprocal reviewers"; 108 other detected reviewers were not reciprocal reviewers of active submissions (Update). Original corrected counts, same date. ^f2
- Flagged Policy A reviews were removed; for "51 Policy A reviewers" with a majority flagged, all reviews were deleted and reviewers removed (enforcement account). Original actions, same date. ^f3
- The update gives "0.0001" as the family-wise error rate for falsely flagging any Policy A review. Original calculation, same date; not empirical per-review error frequency. ^f4

## Views

- Chairs defend agreement enforcement without judging review quality. ^v1

## Summary

PDF watermarks induced phrases; generic text detectors were not used. Humans excluded watermark discussion. Easily evaded detection misses many uses.

## Key numbers

- Reviews, reviewers and papers differ.

## Methods and limits

- Detection yield is not population prevalence.
