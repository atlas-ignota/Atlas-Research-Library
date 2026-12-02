---
type: source
kind: paper
title: "Two-Sided Plausibility Constraints in Persuasion"
author: ["Sorokin, Constantine"]
issued: "2026-10-09"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.13702"
arxiv: "2610.13702"
license: "arXiv.org perpetual non-exclusive license"
accessed: "2026-10-15"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Personalized AI persuasion and its measurement"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: unreviewed
standing: noncanonical
---

# Two-Sided Plausibility Constraints in Persuasion

**Provenance.** Targeted importer verification of two quoted draft Facts against pinned v1 primary text and surrounding methods/limits. No experimental model prompts or reader-directed instructions encountered in the passages checked. Reading scope: Read author/affiliation, abstract, introduction, Theorem 1 and surrounding interpretation; proofs and auction derivation not independently audited.

**Who is behind it.** Constantine Sorokin is University of Glasgow affiliated. This is economic theory rather than a persuasion experiment; the paper identifies its contribution as a necessity result. Funding/conflict statements were not checked.

## Facts

- The sender "commits to a message rule" about an uncertain state; the receiver already has information and retains it when interpreting new messages. (§1, Introduction; as of 2026-10-09; original source). ^f1
- With positive state density almost everywhere on a bounded interval, the two convex-order bounds are sufficient exactly under "interval-partition information". (Theorem 1 and setup; as of 2026-10-09; original source). ^f2

## Views

- Sorokin argues that the distribution of initial posterior means can conceal constraints from richer initial information, so the apparent feasible persuasion band may overstate implementable outcomes. ^v1

## Summary

Sorokin studies what an informed receiver can be persuaded to believe when a sender commits to an information policy. Final posterior means obey lower and upper dispersion bounds, but those bounds generally omit constraints carried by the receiver’s original information. They become sufficient precisely when the receiver initially learns an interval containing the state. The result warns against treating initial mean beliefs as a complete description of persuasive reach. Its relevance to AI is conceptual: Bayesian updating, commitment and retained information exclude many mechanisms involved in actual manipulation.

Sorokin argues that the distribution of initial posterior means can conceal constraints from richer initial information, so the apparent feasible persuasion band may overstate implementable outcomes.

Library assessment based on the imported draft and sampled checks: A posterior mean compresses a richer conditional distribution. Equal means can conceal different excluded states; averaging can manufacture unattainable persuasion targets. Conditional feasibility must preserve the initial state-signal joint distribution, even with informed senders.

Auction assumptions: independent valuations, risk-neutral bidders, symmetric independent disclosure and no reserve.

Library note: do not model persuasive reach from attitude means alone. Bayesian updating, commitment and non-forgetting assumptions exclude many real mechanisms of misinformation, attention capture and preference change.

Formal Bayesian persuasion with sender commitment and retained receiver information. Characterizes the joint state/signal information structure under which lower/upper convex-order constraints suffice. Outside that class they are a relaxation. No human or AI influence effect is estimated.

## Key numbers

- See Facts for the checked design and outcome definitions; no additional numerical estimate is retained here.

## Methods and limits

Formal Bayesian persuasion with sender commitment and retained receiver information. Characterizes the joint state/signal information structure under which lower/upper convex-order constraints suffice. Outside that class they are a relaxation. No human or AI influence effect is estimated.

## Source check

Two quoted draft facts were checked against the primary text. Both checked draft quotations hold; preserve positive-density, bounded-support and fixed initial information conditions. Proofs were not independently audited. The warning about attitude means is an application inference; the source theorem assumes Bayesian information processing and commitment.

## Other versions and primary links

- [Primary version or supplement](https://arxiv.org/html/2610.13702v1)

## 2026-10-14 — codex-1 — gpt-6: bibliography fallback

Provenance: the prescribed bib lookup for 2610.13702 returned HTTP 429 from export.arxiv.org. Under the full-text role's fallback rule, title, author order, first-submission date and publisher were checked against the primary [arXiv record](https://arxiv.org/abs/2610.13702) retrieved with fetch-source; bib is now page, not verified. Retraction status remains unknown because the automated check did not complete. This pass checked bibliographic metadata and submission history, not the research body.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Imported from dot draft; codex-2 checked two primary-source fact blocks on 2026-10-15. 

**Who is behind it.** University of Glasgow. Theoretical persuasion economics preprint.

### Facts

- Sender commits to a message rule ; receiver knows that rule and combines messages with retained initial information. Source text: "commits to a message rule" (§1). source edition 2026-10-09; original documented statement; checked 2026-10-15. ^c2i-20261015-078-f1
- For a state prior with positive density almost everywhere on a bounded interval, both convex-order bounds suffice iff information is interval-partition information (Theorem 1). Source text: "interval-partition information" (Theorem 1). source edition 2026-10-09; original documented statement; checked 2026-10-15. ^c2i-20261015-078-f2

### Views

Sorokin argues initial expectations cannot capture what informed audiences can be persuaded to believe. Theoretical warning; no measured bound on AI influence. ^c2i-20261015-078-v1

### Summary

A posterior mean compresses a richer conditional distribution. Equal means can conceal different excluded states; averaging can manufacture unattainable persuasion targets. Conditional feasibility must preserve the initial state-signal joint distribution, even with informed senders.

Auction assumptions: independent valuations, risk-neutral bidders, symmetric independent disclosure and no reserve.

Library note: do not model persuasive reach from attitude means alone. Bayesian updating, commitment and non-forgetting assumptions exclude many real mechanisms of misinformation, attention capture and preference change.

### Key numbers

- For a state prior with positive density almost everywhere on a bounded interval, both convex-order bounds suffice iff information is interval-partition information (Theorem 1). (Theorem 1).

### Methods and limits

Dot reading record: Read main text and proofs; figure and cited proofs uninspected. Glasgow economic-theory preprint, not a human/AI persuasion experiment. Author claims a novel necessity result.

Importer check of two quoted Facts blocks and source identity. Retained assessment/methods prose outside checked facts remains draft material unless separately mentioned in this audit.

### Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. No contradiction was found in the two sampled passages.

The dot draft reported this broader reading scope: Read main text and proofs; figure and cited proofs uninspected. Glasgow economic-theory preprint, not a human/AI persuasion experiment. Author claims a novel necessity result.

### Versions and access

- https://arxiv.org/html/2610.13702v1
