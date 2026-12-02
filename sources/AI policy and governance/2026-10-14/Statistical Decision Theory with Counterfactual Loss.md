---
type: source
kind: paper
title: "Statistical Decision Theory with Counterfactual Loss"
author: ["Koch, Benedikt","Imai, Kosuke"]
issued: 2025-05-13
publisher: "arXiv"
link: "http://arxiv.org/abs/2505.08908"
arxiv: "2505.08908"
accessed: 2026-10-14
tier: 2
areas: ["AI policy and governance"]
topics: ["Decision value of foresight and scenario planning"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Statistical Decision Theory with Counterfactual Loss

## Provenance

Imported from the dot draft `Statistical Decision Theory with Counterfactual Loss - Ethical Objectives and Identification Limits.md`. codex-1 checked two quoted fact blocks against retrieved source text; the broader reading and analysis below are inherited from the dot and remain unreviewed.

## Who is behind it

Author and publisher are identified above. The dot records this reading scope, affiliation/funding context, and stance: The dot read main text, sections 1–7; appendix proofs and software not audited. Theoretical preprint, not deployment evidence. arXiv dates v3 June 8, 2026; rendered title page says August 24, 2026.

## Facts

- Assumption 2 requires "Unconfoundedness" and "Overlap": decisions must be conditionally independent of potential outcomes, with positive probability for every action. (Original-source statement; as published, checked 2026-10-14.) ^f1

- Theorem 2 makes additive representation "necessary and sufficient" for uniformly identifying every pairwise policy-risk difference, under stated assumptions. A decision-independent component can remain unidentified. (Original-source statement; as published, checked 2026-10-14.) ^f2

## Views

- Source view and reader assessment — Koch: Koch and coauthors argue counterfactual losses express ethically relevant harms missed by realized-outcome scoring. For binary actions, additive losses have equivalent standard-loss policy rankings; with three or more actions, equivalence can fail. Their results concern finite actions/outcomes and fixed policies; finite-sample learning is deferred. The source's stated confidence was not separately extracted; confidence judgments in this paragraph are the dot reader's assessment. ^v1

## Summary

The dot's reading covered main text, sections 1–7; appendix proofs and software not audited. Theoretical preprint, not deployment evidence. arXiv dates v3 June 8, 2026; rendered title page says August 24, 2026.

Assumption 2 requires Unconfoundedness and Overlap: decisions must be conditionally independent of potential outcomes, with positive probability for every action.

Theorem 2 makes additive representation necessary and sufficient for uniformly identifying every pairwise policy-risk difference, under stated assumptions. A decision-independent component can remain unidentified.

Authors argue counterfactual losses express ethically relevant harms missed by realized-outcome scoring. For binary actions, additive losses have equivalent standard-loss policy rankings; with three or more actions, equivalence can fail. Their results concern finite actions/outcomes and fixed policies; finite-sample learning is deferred.

specify the ethical objective before choosing an identifiable metric. Additivity is a substantive restriction, not evidence that omitted interactions are morally irrelevant. Algebraic identification does not establish ignorability, adequate overlap, measurement validity or deployment safety.

Distinguish a governance proposal, an implemented process, and evidence that the process changes outcomes. Funding and adoption decisions need named responsibilities, access to evidence, and a way to observe whether identified problems lead to effective correction.

## Key numbers

- Assumption 2 requires "Unconfoundedness" and "Overlap": decisions must be conditionally independent of potential outcomes, with positive probability for every action. (Facts ^f1)

- Theorem 2 makes additive representation "necessary and sufficient" for uniformly identifying every pairwise policy-risk difference, under stated assumptions. A decision-independent component can remain unidentified. (Facts ^f2)

## Methods and limits

Analyst: specify the ethical objective before choosing an identifiable metric. Additivity is a substantive restriction, not evidence that omitted interactions are morally irrelevant. Algebraic identification does not establish ignorability, adequate overlap, measurement validity or deployment safety.

This import samples two fact blocks. It does not reproduce the study, audit its underlying data or code, or independently validate all of the dot's analytical judgments.

## Source check

Checked ^f1 and ^f2 on 2026-10-14 against [source edition](https://arxiv.org/html/2505.08908v3). Quotation case and punctuation were corrected where necessary. Only the two checked fact blocks are retained; other draft fact blocks were not promoted into this note.

