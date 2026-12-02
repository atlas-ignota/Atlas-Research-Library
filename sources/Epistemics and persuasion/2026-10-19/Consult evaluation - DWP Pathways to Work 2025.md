---
type: "source"
kind: "report"
title: "Consult Evaluation: DWP’s Pathways to Work consultation"
author: ["Incubator for AI"]
issued: "2025-08-27"
publisher: "Incubator for AI"
link: "https://assets.publishing.service.gov.uk/media/68f63fe01c9076042263f0bd/evaluation-report.pdf"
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

# Consult Evaluation: DWP’s Pathways to Work consultation

**Provenance.** Official i.AI evaluation dated 27 August 2025 on its cover, recovered from GOV.UK's asset host. Read main methods and findings, disability comparison, post-close stability check and campaign annex. The report has 28 content pages plus an empty extracted final page; printed pagination begins at 1 on the contents page.

**Who is behind it.** The government developers evaluate their own tool with DWP reviewers. The task is theme mapping, not verifying who submitted an answer. Reviewers were shown Consult's assignments and changed them, so both human-human and model-human comparisons can be anchored by the initial suggestion. Comparison phases also differ in theme-framework revision.

## Facts

- **Unit and sample.** "A total of 87,738 responses to consultation questions were reviewed by 125 people" (Executive summary, PDF p. 1). These are question-answer units across 17 questions, not 87,738 unique people or complete submissions. There were double- and single-review phases; this total is not a fraud count. Original evaluation, August 2025. ^f1

- **Mapping results.** In single review "the themes mapped by Consult were unchanged by the reviewer for 73% of responses"; mean F1 was 0.816 versus 0.710 between reviewers in the double-review phase (p. 10). These are different comparisons and stages, not independent accuracy against objective truth. Original evaluation, 2025. ^f2

- **Review effort and residual themes.** "The median time taken to review a response was 19 seconds"; reviewers used None of the above for 4.5% and added 19,047 theme assignments versus removing 6,498 (p. 12). Timestamp proxy and label operations, not people or verified net time savings. Original evaluation, 2025. ^f3

- **Campaign result was stage-dependent.** The campaign annex reports initial model-human F1 "approximately 0.46 and 0.42" against human-human "around 0.48", followed by single-review F1 "approximately 0.86" (p. 23). These apply to separate campaign questions and evaluation phases; do not replace them with the main-dataset score. Original evaluation, 2025. ^f4

## Views

- **i.AI:** Consult was suitable for broader analysis because mapping agreed well with reviewers, dominant-theme rankings changed little and observed performance did not differ materially by reported disability status (pp. 10–17). This is a limited fairness check, not proof of absence of bias across all groups or rare arguments. ^v1

## Summary

This evaluation scales the live test to DWP's benefits consultation. Its large headline sample counts individual answers to questions rather than respondents. The design begins with double review and then a single-review phase, with additional expert feedback on the theme framework between stages. Reviewers see the model's labels and amend them. That supports a practical assessment of a combined workflow but limits interpretation as an independent human-versus-model accuracy competition.

Single-review agreement is high: 73% of mappings remain unchanged, and mean F1 is 0.816. The comparison human-human score of 0.710 comes from the earlier phase. Reviewers still add many more theme assignments than they remove. The authors assess broad theme rankings and a None of the above rate, while excluding themes below 5% prevalence from the ranking analysis. These are useful aggregate checks with limited sensitivity to rare concerns.

The annex supplies a valuable warning about heterogeneity: a separate campaign sample initially had markedly lower agreement before much stronger single-review results. A post-close check also addresses drift after early theme generation. Disability-status comparisons found similar observed mapping performance, but the study neither authenticates respondents nor stress-tests deliberate synthetic submissions. Median review duration is a timestamp-derived 19 seconds, not the measured net cost of replacing the entire consultation-analysis workflow.

## Key numbers

- 87,738 question-answer units, 125 reviewers: PDF p. 1.
- 73% unchanged; F1 0.816 model-human versus 0.710 human-human: p. 10.
- 19-second median; 4.5% None of the above: p. 12.
- Campaign initial 0.46/0.42 versus human-human 0.48; later 0.86: p. 23.

## Methods and limits

- Nonblind review, changed frameworks and separate phases; reviewer labels are not unquestioned ground truth.
- Ranking analysis excludes themes below 5% frequency (p. 9).
- No authentic-person count, AI-authorship detector or adversarial injection evaluation.
