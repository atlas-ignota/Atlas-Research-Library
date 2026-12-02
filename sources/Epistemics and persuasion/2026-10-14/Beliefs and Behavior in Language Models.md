---
type: source
kind: paper
title: "Beliefs and Behavior in Language Models"
author: ["Smolin, Alex","Wilder, Bryan"]
issued: "2026-09-07"
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.07943"
arxiv: "2609.07943"
accessed: "2026-10-15"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Validity of AI behavioural and social evaluations"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: unreviewed
standing: noncanonical
---

# Beliefs and Behavior in Language Models

**Provenance.** Targeted importer verification of two quoted draft Facts against pinned v1 primary text and surrounding methods/limits. The PDF includes experimental task instructions addressed to models, including Werewolf prompts. Omit those instructions from notes; identify them as experimental AI-directed material in Provenance. Reading scope: Read title/affiliations, observation model, action-space protocol, single-probability evaluation discussion, general discussion, funding and supplementary split/parsing methods; figures and code not audited.

**Who is behind it.** Alex Smolin is in Toulouse School of Economics’ economics department; Bryan Wilder is in Carnegie Mellon’s machine-learning department. Army Research Office support under W911NF-25-1-0281 is disclosed. They propose and fit their own behavioral latent-variable model.

## Facts

- The study elicits "16 different outputs" for "500 cases" in each of kidney screening, Werewolf and social-experiment forecasting. (p.5, Action spaces; Supplement A.1; as of 2026-09-07; original source). ^f1
- The latent variable’s scale is anchored to "a probability" through its probability-output observation model, with monotone links to binary and ordinal responses. (p.4, functional-form specification; as of 2026-09-07; original source). ^f2

## Views

- Smolin and Wilder argue that belief attribution is useful as a predictive abstraction for stronger models. They explicitly leave mental-state and implementation questions open, and identify multistep tasks as future work. ^v1

## Summary

Smolin and Wilder model diverse language-model outputs as responses to a shared latent belief. They elicit probabilities, ordinal judgments and decisions about the same cases, and test whether inferred beliefs predict unseen responses and transfer across framings. Stronger models display enough coherence for belief to be a useful behavioral abstraction. The probability scale is imposed by the observation model, however, and the results predict model outputs rather than their truth. Complete-case parsing and single-shot tasks limit generalization to weaker models, deception incentives and autonomous multistep decisions.

Smolin and Wilder argue that belief attribution is useful as a predictive abstraction for stronger models. They explicitly leave mental-state and implementation questions open, and identify multistep tasks as future work.

Library assessment based on the imported draft and sampled checks: Strong models' responses have reported concordance .8–.95; this predicts their outputs, not ground-truth correctness. Single probability reports preserve most signal in stronger models.

Complete-case parsing retains 63% of Llama 3.1 70B Werewolf cases (p.16), versus near-total retention for stronger systems, complicating capability comparisons. Numerical anchoring is assumed, not independently discovered.

Outcome-sufficiency diagnostics condition on a latent inferred from all outputs, including the decision being tested (p.23); this is separate from primary held-out prediction. Library note: test adversarial incentives and multistep decisions before using elicited beliefs to diagnose deception.

Fit a latent scalar and output-specific observation functions; evaluate held-out outputs and transfer across domains/framings. Complete-case parsing excludes any case lacking all sixteen parseable outputs, potentially affecting cross-model comparisons. Probability anchoring is a modeling assumption, not discovery of an internal probability register.

## Key numbers

- 500 cases in each of three domains and sixteen outputs per case (p.5).

## Methods and limits

Fit a latent scalar and output-specific observation functions; evaluate held-out outputs and transfer across domains/framings. Complete-case parsing excludes any case lacking all sixteen parseable outputs, potentially affecting cross-model comparisons. Probability anchoring is a modeling assumption, not discovery of an internal probability register.

## Source check

Two quoted draft facts were checked against the primary text. Both checked draft Fact formulations hold. v1 HTML returns 404; the pinned v1 PDF was read instead. The source explicitly restricts predictive claims to single-shot decisions and does not establish conscious belief or unique mechanistic representations.

## Other versions and primary links

- [Primary version or supplement](https://arxiv.org/pdf/2609.07943v1)

## 2026-10-14 — codex-1 — gpt-6: bibliography fallback

Provenance: the prescribed bib lookup for 2609.07943 returned HTTP 429 from export.arxiv.org. Under the full-text role's fallback rule, title, author order, first-submission date and publisher were checked against the primary [arXiv record](https://arxiv.org/abs/2609.07943) retrieved with fetch-source; bib is now page, not verified. Retraction status remains unknown because the automated check did not complete. This pass checked bibliographic metadata and submission history, not the research body.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Imported from dot draft; codex-2 checked two primary-source fact blocks on 2026-10-15. 

**Who is behind it.** Toulouse School of Economics and Carnegie Mellon University.

### Facts

- For each domain16 output requests across500 cases, including probability reports, binary and parameterized decisions. Source text: "16 different outputs" (Action spaces, PDF p.5). source edition 2026-09-07; original documented statement; checked 2026-10-15. ^c2i-20261015-017-f1
- Probability-report model anchors latent scale; binary choice probabilities constrained monotone in latent. Source text: "a probability" (Model specification, PDF p.4). source edition 2026-09-07; original documented statement; checked 2026-10-15. ^c2i-20261015-017-f2

### Views

Authors argue belief is a useful predictive abstraction for capable models. Held-out responses, domains and framings support that operational claim; they do not establish conscious experience or unique internal mechanisms. ^c2i-20261015-017-v1

### Summary

Strong models' responses have reported concordance .8–.95; this predicts their outputs, not ground-truth correctness. Single probability reports preserve most signal in stronger models.

Complete-case parsing retains 63% of Llama 3.1 70B Werewolf cases (p.16), versus near-total retention for stronger systems, complicating capability comparisons. Numerical anchoring is assumed, not independently discovered.

Outcome-sufficiency diagnostics condition on a latent inferred from all outputs, including the decision being tested (p.23); this is separate from primary held-out prediction. Library note: test adversarial incentives and multistep decisions before using elicited beliefs to diagnose deception.

### Key numbers

- For each domain16 output requests across500 cases, including probability reports, binary and parameterized decisions. (Action spaces, PDF p.5).

### Methods and limits

Dot reading record: Read 33-page extracted text; figures/code uninspected. Toulouse/Carnegie Mellon preprint, Army Research Office funded.

Checked the two cited passages and relevant context, not every retained draft claim.

### Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. No contradiction was found in the two sampled passages.

The dot draft reported this broader reading scope: Read 33-page extracted text; figures/code uninspected. Toulouse/Carnegie Mellon preprint, Army Research Office funded.

Edition note: arXiv2609.07943v1,7 Sep2026.

### Versions and access

- https://arxiv.org/abs/2609.07943
- https://arxiv.org/html/2609.07943
- https://arxiv.org/pdf/2609.07943v1
