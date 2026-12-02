---
type: source
kind: paper
title: "Three Years of r/ChatGPT: Societal Impact Evaluations from Social Media Data"
author: ["Dai, Jessica", "Garcia, Sean", "Pierson, Emma", "Recht, Benjamin", "Haghtalab, Nika"]
issued: 2026-06-04
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.05750"
accessed: "2026-10-12"
tier: 1
arxiv: "2606.05750"
doi: "10.48550/arXiv.2606.05750"
license: "CC BY 4.0"
areas: ["Epistemics and persuasion", "AI policy and governance"]
topics: ["Validity of AI behavioural and social evaluations"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
imported-from: "dot 2026-10-12/PuLSE - Public AI Impact Signals and Retrospective Early Warning.md"
csl-type: preprint
---

# Three Years of r/ChatGPT: Societal Impact Evaluations from Social Media Data

**Provenance.** Imported from the dot draft after two primary-source fact checks on 2026-10-12. Reading scope: Metadata, data exclusions, feature construction and retrospective methodology passages.

**Who is behind it.** Berkeley-affiliated research team evaluates public-data monitoring; funding list not rechecked.

## Facts

- Corpus has 137,154 posts from 89,346 users, Dec 2022–Nov 2025, with deleted/removed/short/low-comment material excluded. "137,154 posts" (1.2). As of 2026-06-04. Original: this source's own study, proposal or organizational report. [Source](https://arxiv.org/html/2606.05750v1). ^f1
- GPT-4.1-mini interprets learned features and repeatedly labels samples. "gpt-4.1-mini" (2.1–2.2). As of 2026-06-04. Original: this source's own study, proposal or organizational report. [Source](https://arxiv.org/html/2606.05750v1). ^f2

## Views

- Authors propose public longitudinal feedback as an independent signal of unexpected societal impact. Confidence/weight is limited by the reading scope above. [Source](https://arxiv.org/html/2606.05750v1). ^v1

## Summary

**Import synthesis.** The following summary transforms the supplied dot draft and the checked passages; details explicitly attributed to the draft were not independently rechecked in this pass.

This expansion summarizes the supplied dot draft. Details beyond the two checked Facts are attributed to that draft and were not independently resampled in this pass.

A public-data monitoring method that discovers changing topics in Reddit posts and retrospectively simulates sequential alerts. Useful for independent horizon scanning without proprietary usage logs. Analysis covers 137,154 posts from 89,346 users, December 2022–November 2025 (§1.2, p.4). Deleted, removed, moderator and non-indexable posts are excluded, as are short or low-comment posts. This selects surviving and engaged discourse, not a probability sample of ChatGPT users. Features are interpreted and labeled using gpt-4.1-mini (§2.1–2.2, pp.4–5). Sparse autoencoder representations and repeated model labeling are measurement machinery, not independent human validation of every label. Monitoring uses tolerance β = 1.05 and target α = 0.1 (§4.2, p.13). Dai and colleagues argue public feedback can identify unexpected societal effects earlier than product-response cycles. Strong proof-of-concept for finding temporal patterns; moderate evidence for prospective operational usefulness, which requires genuinely out-of-sample monitoring and a response process. A rise in discussion can reflect salience, changing selection or actual use. It does not by itself establish the magnitude or sign of welfare effects. Alerts depend on feature representation, test-start date and multiplicity.

The expanded account preserves the recorded reading boundary; it supplies context from the draft rather than additional independent verification.

## Key numbers

- 137,154 posts; 89,346 users (1.2).

## Methods and limits

- SelectedRedditdata, embedding/SAEfeatures andLLMlabels; temporal association rather than causal effects.

## Source check

Checked only the two Facts retained above. Views and Summary retain the draft contributor's synthesis, with unsampled summary details explicitly attributed. Only the two Facts were independently checked against primary text in this pass; the complete original draft is archived. Two original draft facts confirmed against primary passages read this session.
- Dot'sOpenAI chronology critique not independently repeated here; preserve as attributed imported analysis.

Current bibliography and retraction status are recorded in frontmatter; the original import checks above retain their edition and reading boundaries.

## Bibliographic verification

On 2026-10-13, the supplied bibliography helper verified identifier 2606.05750v1 and returned `retracted: false`. This pass read the registry output; the paper body was not reread. Existing edition-specific reading evidence remains dated to its original pass.
