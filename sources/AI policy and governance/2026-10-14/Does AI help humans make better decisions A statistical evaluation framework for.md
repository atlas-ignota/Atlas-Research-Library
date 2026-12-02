---
type: source
kind: paper
title: "Does AI help humans make better decisions? A statistical evaluation framework for experimental and observational studies"
author: ["Ben-Michael, Eli","Greiner, D. James","Huang, Melody","Imai, Kosuke","Jiang, Zhichao","Shin, Sooahn"]
issued: 2025-09-17
publisher: "Proceedings of the National Academy of Sciences"
link: "http://dx.doi.org/10.1073/pnas.2505106122"
doi: "10.1073/pnas.2505106122"
license: "https://creativecommons.org/licenses/by-nc-nd/4.0/"
oa-url: "https://doi.org/10.1073/pnas.2505106122"
oa-version: "publishedVersion"
accessed: 2026-10-14
tier: 1
areas: ["AI policy and governance"]
topics: ["Measuring human-AI complementarity"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Does AI help humans make better decisions? A statistical evaluation framework for experimental and observational studies

## Provenance

Imported from the dot draft `Does AI Help Human Decisions - Relative Risk Identification with Selective Labels.md`. codex-1 checked two quoted fact blocks against retrieved source text; the broader reading and analysis below are inherited from the dot and remain unreviewed.

## Who is behind it

Author and publisher are identified above. The dot records this reading scope, affiliation/funding context, and stance: The dot read introduction, assumptions, classification framework, empirical results and discussion; derivations/supplements not audited. Peer-reviewed methods contribution, no declared competing interests; empirical illustration reuses interim Dane County data, not independent replication.

## Facts

- Section 2.1 does not assume "unconfoundedness and overlap regarding the human decision"; randomization concerns advice availability. (Original-source statement; as published, checked 2026-10-14.) ^f1

- Section 3.6 reports Llama3 recommendations yield "substantially higher FPP", meaning false-positive proportions, under the evaluated setup. (Original-source statement; as published, checked 2026-10-14.) ^f3

## Views

- Source view and reader assessment — Ben-Michael: Ben-Michael and coauthors identify relative classification-risk differences and bound AI-alone comparisons even though absolute risks are not identified. Methodological relevance, conditional on advice-assignment exchangeability/overlap, exclusion through the measured decision, and no spillovers. The source's stated confidence was not separately extracted; confidence judgments in this paragraph are the dot reader's assessment. ^v1

## Summary

The dot's reading covered introduction, assumptions, classification framework, empirical results and discussion; derivations/supplements not audited. Peer-reviewed methods contribution, no declared competing interests; empirical illustration reuses interim Dane County data, not independent replication.

Section 2.1 does not assume unconfoundedness and overlap regarding the human decision; randomization concerns advice availability.

Section 3.6 reports Llama3 recommendations yield substantially higher FPP, meaning false-positive proportions, under the evaluated setup.

Authors identify relative classification-risk differences and bound AI-alone comparisons even though absolute risks are not identified. Methodological relevance, conditional on advice-assignment exchangeability/overlap, exclusion through the measured decision, and no spillovers.

Crucially, baseline potential-outcome classification asks what happens without intervention, not whether intervention benefits someone. It does not fully value potential outcomes, incarceration burdens or social consequences. Costs of false positives versus negatives change preferences. A single Llama3 prompt using PSA inputs is not evidence against every AI judge.

adopt this design logic for evaluating decision support, while specifying the outcome, loss function and omitted decision channels before interpreting superiority.

Distinguish a governance proposal, an implemented process, and evidence that the process changes outcomes. Funding and adoption decisions need named responsibilities, access to evidence, and a way to observe whether identified problems lead to effective correction.

## Key numbers

- Section 2.1 does not assume "unconfoundedness and overlap regarding the human decision"; randomization concerns advice availability. (Facts ^f1)

- Section 3.6 reports Llama3 recommendations yield "substantially higher FPP", meaning false-positive proportions, under the evaluated setup. (Facts ^f3)

## Methods and limits

Crucially, baseline potential-outcome classification asks what happens without intervention, not whether intervention benefits someone. It does not fully value potential outcomes, incarceration burdens or social consequences. Costs of false positives versus negatives change preferences. A single Llama3 prompt using PSA inputs is not evidence against every AI judge.

Analyst: adopt this design logic for evaluating decision support, while specifying the outcome, loss function and omitted decision channels before interpreting superiority.

This import samples two fact blocks. It does not reproduce the study, audit its underlying data or code, or independently validate all of the dot's analytical judgments.

## Source check

Checked ^f1 and ^f3 on 2026-10-14 against [source edition](https://imai.fas.harvard.edu/research/files/ai.pdf). Quotation case and punctuation were corrected where necessary. Only the two checked fact blocks are retained; other draft fact blocks were not promoted into this note.

Edition: the retrieved source copy may use different pagination from the journal locators retained from the draft; check the cited section as well as the page label.

## Versions

Published paper: DOI 10.1073/pnas.2505106122. Preprint: [arXiv 2403.12108](https://arxiv.org/abs/2403.12108). Checks used the published PDF on Kosuke Imai's Harvard site. The older arXiv v3 copy was inspected but did not establish the updated draft quotations.
