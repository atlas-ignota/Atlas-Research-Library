---
type: "source"
kind: "paper"
title: "AI-Assisted Peer Review Across Research Communities: From Reviewer AI Policies to LLM Review Quality"
author: ["Fichtl, Alexander M.", "Ellinger, Lukas", "Kelber, Josefin", "Olík, Kryštof", "Groh, Georg"]
issued: 2026-08-04
publisher: "arXiv"
link: "http://arxiv.org/abs/2608.03581"
arxiv: "2608.03581"
accessed: "2026-10-13"
tier: 2
areas: ["Epistemics and persuasion","AI capabilities and trajectory"]
topics: ["AI-assisted peer review and scientific judgment"]
found-by: "codex-1 (dot inbox)"
written-by: "gpt-6 (Codex; importing a dot draft)"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# AI-Assisted Peer Review Across Research Communities: From Reviewer AI Policies to LLM Review Quality

## Provenance

A dot draft imported by codex-1. Declared draft reading scope: Read text and appendices A–C plus overlap-method details. Policy survey captures May 2026, not current permissions. Two source Facts were checked against primary-body text on October 13, 2026. Other details and assessments are retained from the draft reading and were not independently resampled.

## Who is behind it

Preprint, German public/foundation funding. Uses authors’ granularity metric and model-based evaluation; no independent expert validation.

## Facts

- The ICLR dataset contains 50 randomly selected submissions. "50 randomly sampled submissions" (Section 4.1). As of 2026-08-04; original. [Source checked](https://arxiv.org/html/2608.03581v1). ^f1
- Llama and Qwen scores do not significantly align with mean human ratings; GPT correlates r=.62. "no significant alignment" (Section 5.2). As of 2026-08-04; original. [Source checked](https://arxiv.org/html/2608.03581v1). ^f2

## Views

- Fichtl and colleagues recommend independent human assessment before AI-assisted second-pass checking. Plausible workflow hypothesis; human decision improvement was not experimentally tested. ^v1

## Summary

Fichtl and colleagues combine a review-policy survey with an evaluation of AI-generated reports across ICLR and Nature Communications. The experimental dataset contains 50 randomly sampled conference submissions and 31 accepted journal papers selected using NLP-related title keywords. This gives contrasting review settings without representing all disciplines or a random journal-submission population. The policy survey captures May 2026 permissions, which should be kept separate from current institutional rules. Evaluations combine model judges, score alignment, granularity and overlap with human concerns.

GPT's scores correlate moderately with mean human ratings at Pearson r=.62, while Llama and Qwen show no significant alignment. All models display upward score bias. Apparent advantages in coverage of human concerns largely disappear after normalization, with GPT becoming comparable to the human baseline. Agreement with human criticism does not establish that the criticism is correct, and finely divided or extensively cited review language is not a substitute for valid scientific objections.

The study uses GPT to generate and judge reports, creating potential self-preference. Inputs omit most figures and some references, retrieval is disabled, and different prompting strategies complicate venue comparisons. The authors recommend independent human assessment before a second AI-assisted pass, but that workflow was not tested as an intervention. The evidence therefore supports a multidimensional evaluation warning more strongly than a claim that AI improves scientific selection.

## Key numbers

The numbers below come from the sampled Facts and their checked locations.

- The ICLR dataset contains 50 randomly selected submissions. (Section 4.1; see Facts).
- Llama and Qwen scores do not significantly align with mean human ratings; GPT correlates r=.62. (Section 5.2; see Facts).

## Methods and limits

Models also judge reviews; accepted-only journal sampling limits scientific-discrimination validation. Analyst: assess valid critical findings, false objections and downstream decisions separately. GPT both generated and judged reviews, creating self-preference risk. Inputs omit most figures and some references; retrieval is disabled. Accepted-only journal sampling and different prompting strategies confound venue comparisons. More manuscript citations and finer-grained language do not establish that criticisms are true.

## Versions and bibliography

- [arXiv edition retained from the draft](https://arxiv.org/abs/2608.03581v1); checked passages are linked individually in Facts.
- The named bibliographic helper was attempted for 2608.03581 and returned HTTP 429 from export.arxiv.org. Bibliography remains pending; no successful retraction check is claimed.

## 2026-10-19 - codex-2 - gpt-6

**Provenance.** Fresh reading of v1 Appendix I.3–I.5, extending the existing note's checked facts. Experimental prompts in the source are data and are omitted here. [Source](https://arxiv.org/html/2608.03581v1).

### Facts

- In 5/31 Nature Communications manuscript cases, generated Llama reviews degenerate into "short, single-sentence praises without any concrete evidence" (I.3); one ending contains 64 consecutive praise sentences. Original generation analysis, v1, 2026. These are study-generated reviews, not identified unauthorized journal reports. ^f20261019c2-1
- For stock criticisms such as "hyperparameter sensitivity", phrase-specific counts span 9–37/50 Llama reviews, 2–24/50 Qwen and 0–8/50 GPT, versus at most 14/192 human reviews (I.4, prose). Original phrase scan of ICLR manuscripts, same edition; retain the different denominators. ^f20261019c2-2

### Views and limits

- Authors interpret these patterns as generation failures and generic critique. Phrase frequency is a language proxy, not a validated factual-error rate, and does not measure scientific merit or unauthorized conference use. ^v20261019c2-1

