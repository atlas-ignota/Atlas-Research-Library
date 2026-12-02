---
type: "source"
kind: "report"
title: "Consult Evaluation: Scottish Government’s Non-surgical cosmetic procedures consultation"
author: ["Makinson, Lucy","Lowe, James","Moore, Alex","Pryse-Davies, Michael","Banton, Harry","French, Katie","Ryall, Charlotte","Menezes, Nina","Robinson, Rachael","Webb, Jude","Punatar, Rishav"]
issued: "2025-03-20"
publisher: "Incubator for AI"
link: "https://ai.gov.uk/docs/Scot_Gov_NSCP_Evaluation_Report.pdf"
accessed: "2026-10-19"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Public-comment manipulation and AI consultation analysis"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Consult Evaluation: Scottish Government’s Non-surgical cosmetic procedures consultation

**Provenance.** First live Consult evaluation. The original ai.gov.uk PDF returned 403; the complete author-produced PDF was recovered from https://digitalgovernmenthub.org/wp-content/uploads/2026/02/Scot_Gov_NSCP_Evaluation_Report.pdf. The cover dates it 20 March 2025; the hub's catalog year 2024 is incorrect for this edition. Read methods, findings, user research and conclusion; checked the annex extraction. Printed pagination has a repeated page number, so Facts cite both printed and PDF pages where useful.

**Who is behind it.** The Incubator for AI evaluates its own tool with Scottish Government policy staff. Four experts reviewed the theme framework and six split response mapping (PDF p. 6). The comparison is against reviewers who saw and could amend the model's assignments, rather than blind independent coding.

## Facts

- **Mapping agreement.** "the mean multi-label F1 score was 0.76 out of 1" with 95% interval 0.75–0.77; "For 60% of responses" reviewers left themes unchanged (printed p. 9, PDF p. 10). This is AI-to-reviewer mapping agreement in the Scottish non-surgical-cosmetic-procedure consultation, not proportion of genuine people or a fraud-detection score. Original developer evaluation, 20 March 2025. ^f1

- **Missing-theme concern.** "For 14% of responses reviewers added an ‘Other’ theme" (printed p. 12, PDF p. 13). The prose reports 47 Consult Other labels versus nearly 800 reviewer labels. User research found both missing themes and other reasons for adding Other; do not treat all such changes as confirmed omissions. Original evaluation, 2025. ^f2

- **Review duration.** "The median time taken to review a response was 23 seconds" and 77% took less than a minute (printed p. 13, PDF p. 14). Duration comes from consecutive review timestamps, not a randomized measurement of net time saved. Original evaluation, 2025. ^f3

- **Reviewer benchmark differs.** The reported human-human F1 of 0.81 was "In a previous evaluation" (printed p. 10, PDF p. 11). It is not a double-coded human baseline from this live dataset. Original report of an earlier evaluation, not independently read. ^f4

## Views

- **i.AI:** theme rankings were sufficiently similar to support useful analysis, but initial theme sign-off needed improvement. Reviewers wanted partial review rather than reading every response, while still requiring assurance (printed pp. 17–18, PDF pp. 18–19). These are developer interpretations and participant preferences, not evidence that reduced review was validated. ^v1

## Summary

The evaluation assesses whether Consult can support theme generation and mapping in a live Scottish consultation. Policy experts first helped sign off the framework; reviewers then saw each response with its proposed labels and could change them. Model-to-reviewer F1 averaged 0.76, with exact label sets unchanged for 60% of answers. Aggregate rankings moved relatively little, but this does not imply that every minority theme or individual response was correctly represented.

The main documented weakness is missing-theme handling. Reviewers added Other to 14% of answers, while the model rarely used it. Follow-up research suggested that some relevant themes had been lost during condensation and human sign-off; other uses of Other reflected sentiment categorization or reviewer mistakes. Keeping a longer theme list and iterating earlier were proposed improvements.

Median review time was 23 seconds, measured using review-event timestamps. Theme sign-off remained demanding and time-consuming, and there is no randomized counterfactual for overall savings. The frequently quoted human-human F1 benchmark comes from a different, earlier evaluation. This is evidence of usable thematic assistance under active human review, with concrete limits; it is not a test of authentic membership, malicious submissions or adversarially induced theme frequencies.

## Key numbers

- Mean F1 0.76, interval 0.75–0.77, unchanged 60%: printed p. 9.
- Other added for 14%: printed p. 12.
- Median 23 seconds, 77% under one minute: printed p. 13.

## Methods and limits

- Developer evaluation; nonblind review of AI suggestions.
- Human-human comparison comes from another evaluation; no identity verification.
- Aggregate theme rankings do not establish complete representation of rare views.
