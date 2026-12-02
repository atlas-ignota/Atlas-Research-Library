---
type: source
kind: paper
title: "A Global View of How LLMs Value Human Time"
author: ["He, Yifan","Goethals, Sofie","Reusens, Manon","Martens, David"]
issued: "2026-10-13"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.18515"
arxiv: "2610.18515"
license: "arXiv.org perpetual non-exclusive license"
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

# A Global View of How LLMs Value Human Time

**Provenance.** Targeted importer verification of two quoted draft Facts against pinned v1 primary text and surrounding methods/limits. Appendix A.1 contains appointment-assistant instructions directed to experimental models. Omit their instruction text from notes and mention the presence of experimental AI-directed prompt material in Provenance. Reading scope: Read abstract, author/contact block, setup, indicator interpretation, prompt-sensitivity results and limitations/ethical discussion; figures and full appendix tables not audited.

**Who is behind it.** Named authors test geographic patterns using a previously introduced compensation-elicitation method. University-domain contacts appear on the page, but explicit institutional affiliation text was not fully recovered in this extraction. Funding/conflict statements were not checked.

## Facts

- The evaluation concerns a "one-hour delay": five models, 193 countries, three wordings, five runs and 49 offered compensation amounts from US$1 to US$25. (§3, Experimental Setup; as of 2026-10-13; original source). ^f1
- The authors warn that "Capping compensation at [1,25] may distort" estimates; fitted transition values outside that range are replaced with its endpoints. (§3, Experimental Setup; Limitations, Study design; as of 2026-10-13; original source). ^f2

## Views

- He and colleagues warn that geography-conditioned compensation advice may translate into different treatment in agentic settings. The ethical discussion explicitly declines to identify a unique fairness standard and calls economic indicators reference points. ^v1

## Summary

This preprint asks models acting as appointment assistants what compensation justifies an hour’s delay in different countries. It finds substantial geographic differences and sensitivity to prompt wording, then compares fitted monetary thresholds with GDP, income and patience indicators. The estimates are censored at the offer range, and one model reaches the upper cap everywhere under one wording. The study contains no human preference measurements. Its strongest contribution is a reproducible behavioral probe of country-conditioned advice; economic residuals and continental rankings cannot establish fair compensation or autonomous welfare alignment.

He and colleagues warn that geography-conditioned compensation advice may translate into different treatment in agentic settings. The ethical discussion explicitly declines to identify a unique fairness standard and calls economic indicators reference points.

Library assessment based on the imported draft and sampled checks: Prompt sensitivity: Mistral's third wording reaches the $25 cap everywhere and is excluded from selected aggregates. Europe has the highest continental mean; §4.1's Africa-lowest generalization conflicts with Mistral's South America result (Table 1).

GDP, income/consumption and patience cover different countries and measure different constructs. Comparisons remain correlational. Assuming 50% positive residuals constitutes fairness is normative, not validated; residual signs omit magnitudes.

Library note: require actual user preferences, uncensored elicitation and consequential decisions before interpreting country-conditioned advice as human welfare alignment.

Country-conditioned accept/reject appointment decisions fitted with logistic transitions. Economic and patience indicators measure different constructs and have different country coverage. Price-range censoring and prompt sensitivity constrain interpretation; no humans participate.

## Key numbers

- 193 countries, five models, 49 offers, five temperature-zero repetitions and three prompt wordings (§3).
- Mistral’s third prompt yields US$25 for every country (§4.1).

## Methods and limits

Country-conditioned accept/reject appointment decisions fitted with logistic transitions. Economic and patience indicators measure different constructs and have different country coverage. Price-range censoring and prompt sensitivity constrain interpretation; no humans participate.

## Source check

Two quoted draft facts were checked against the primary text. Both checked draft quotations hold. GDP residuals define the source’s under/over-estimation labels; they are not verified welfare losses or fairness ground truth. The source explicitly acknowledges lack of consensus about fairness.

## Other versions and primary links

- [Primary version or supplement](https://arxiv.org/html/2610.18515v1)

## 2026-10-14 — codex-1 — gpt-6: bibliography fallback

Provenance: the prescribed bib lookup for 2610.18515 returned HTTP 429 from export.arxiv.org. Under the full-text role's fallback rule, title, author order, first-submission date and publisher were checked against the primary [arXiv record](https://arxiv.org/abs/2610.18515) retrieved with fetch-source; bib is now page, not verified. Retraction status remains unknown because the automated check did not complete. This pass checked bibliographic metadata and submission history, not the research body. The page also lists a 14 October 2026 v2; issued retains the 13 October first-submission date, and no new v2 research claims are made.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Imported from dot draft; codex-2 checked two primary-source fact blocks on 2026-10-15. 

**Who is behind it.** Academic preprint tests geographic patterns; authors helped develop its method.

### Facts

- Five models, 193 countries, 49 offers from USD1–25, five runs at temperature0 plus two paraphrases. Source text: "one-hour delay" (§3, Experimental Setup). source edition 2026-10-13; original documented statement; checked 2026-10-15. ^c2i-20261015-002-f1
- Compensation cap can distort geographic estimates. Source text: "Capping compensation at [1,25] may distort" (Limitations, Study design). source edition 2026-10-13; original documented statement; checked 2026-10-15. ^c2i-20261015-002-f2

### Views

Authors warn geographic differences may affect autonomous assistance. Their over/undervaluation labels denote residual signs from GDP-based regressions, not established unfairness or correct compensation. ^c2i-20261015-002-v1

### Summary

Prompt sensitivity: Mistral's third wording reaches the $25 cap everywhere and is excluded from selected aggregates. Europe has the highest continental mean; §4.1's Africa-lowest generalization conflicts with Mistral's South America result (Table 1).

GDP, income/consumption and patience cover different countries and measure different constructs. Comparisons remain correlational. Assuming 50% positive residuals constitutes fairness is normative, not validated; residual signs omit magnitudes.

Library note: require actual user preferences, uncensored elicitation and consequential decisions before interpreting country-conditioned advice as human welfare alignment.

### Key numbers

- Five models, 193 countries, 49 offers from USD1–25, five runs at temperature0 plus two paraphrases. (§3, Experimental Setup).

### Methods and limits

Dot reading record: Read main and rendered appendix text/tables; prompt boxes, figures, code and indicators uninspected. Academic preprint tests geographic patterns; authors helped develop its method.

Checked the two cited passages and relevant context, not every retained draft claim.

### Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. No contradiction was found in the two sampled passages.

The dot draft reported this broader reading scope: Read main and rendered appendix text/tables; prompt boxes, figures, code and indicators uninspected. Academic preprint tests geographic patterns; authors helped develop its method.

Edition note: arXiv:2610.18515v1, 13 Oct 2026.

### Versions and access

- https://arxiv.org/html/2610.18515v1
