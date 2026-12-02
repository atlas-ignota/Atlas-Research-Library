---
type: source
kind: paper
title: "Reporting of Death in US Food and Drug Administration Medical Device Adverse Event Reports in Categories Other Than Death"
author: ["Lalani, Christina", "Kunwar, Elysha M.", "Kinard, Madris", "Dhruva, Sanket S.", "Redberg, Rita F."]
issued: 2021-09-01
publisher: "JAMA Internal Medicine"
link: "https://doi.org/10.1001/jamainternmed.2021.3942"
doi: "10.1001/jamainternmed.2021.3942"
accessed: 2026-10-15
tier: 1
areas: ["AI security and control"]
topics: ["Incident report fields and coding reliability"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Reporting of death in FDA device reports in categories other than death (Lalani et al., 2021)

**Provenance.** A JAMA Internal Medicine research letter or original investigation (published 2021). Only the abstract was read, from Europe PMC's record, retrieved by a delegated reader. The full text (PMC8314174, submitted version per `bib`) returned an error, so `full-text: wanted`. Quotes come from the abstract only.

**Who is behind it.** UCSF researchers including Rita Redberg, a long-time critic of FDA device oversight, and Sanket Dhruva (affiliations from authorship; not checked against the full text). The study is a critique of the reporting system.

## Facts
- Method: natural-language search of MAUDE reports from "December 31, 1991, to April 30, 2020" for terms suggesting patient death, plus "Manual review of a random sample of 1000 adverse event reports not classified as death" (Abstract). ^f1
- Of reports with death terms, "151 145 (52.1%) were classified by the reporter as death and 47.9% were classified as malfunction, injury, other, or missing" (Abstract). ^f2
- "the percentage of reports with deaths that were not classified as deaths was 23% (95% CI, 20%-25%)", and "The overall percentage of missed deaths, defined as the percentage of deaths that were classified in other categories, was 17% (95% CI, 16%-19%)" (Abstract). ^f3

## Views
- The authors conclude that many reports in MAUDE involving a patient death are classified in other categories (Abstract, Conclusions; wording truncated in the record read). ^v1

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed): full-paper reading

**Provenance.** Read the recovered PMC HTML article, including Methods, results, Limitations, disclosures and references. This extends the earlier abstract-only scope; the full text uses section/table locations rather than PDF page numbers.

### Additional facts

- Selection relied on "proprietary software (Device Events)" (Methods, Data Source). The search thesaurus is "protected as a trade secret" (Data Sharing Statement). Original study, data through 30 April 2020; checked 15 October 2026. ^c2ft-20261015-jama-f1
- Narrative adjudication was by "One of 2 authors (C.L. and E.M.K.)" (Methods, Primary Outcome); independent double coding and an agreement statistic are not stated there. Original study; same dates. ^c2ft-20261015-jama-f2

## Summary

Lalani and colleagues studied whether the category assigned to a medical-device adverse-event report matched death described in its narrative. They used Device Events, a proprietary interface and natural-language search system, to identify MAUDE reports from 31 December 1991 to 30 April 2020 containing at least one of 70 terms associated with death. This selected 290,141 reports, of which 151,145 were already categorized as death and 138,996 were categorized otherwise. The authors then manually reviewed narrative descriptions to estimate how often those other categories concealed a death.

A random sample of 1,000 reports in the latter group yielded an estimated 23% misclassification share. Applying that share to the keyword-positive, non-death-category pool implied approximately 31,552 additional death reports. The resulting 17% missed-death figure uses all estimated death reports as its denominator; it is distinct from both the 23% sample share and the 47.9% of keyword-positive reports initially categorized otherwise. The term-by-term review covered 7,951 reports and found 62 useful terms, including 17 for which every reviewed report described death.

This is a study of reporter classification within a keyword-selected corpus, not a measure of mortality caused by devices or the fraction of all deaths reported to MAUDE. Cases without the chosen death language could be missed. The authors argue that narrative searches and clearer forms could improve regulator review and encourage physicians, hospitals and patients to report directly. Arnold Ventures funded the work; Kinard was CEO of the proprietary data-service provider.

## Key numbers

- 290,141 keyword-positive reports: 151,145 death-coded (52.1%) and 138,996 in other categories (47.9%) (Results, Sample Characteristics; Table 1).
- 1,000-report random sample: estimated 23% (95% CI20–25%) of keyword-positive non-death-coded reports described a death; inferred additional death reports approximately31,552 (Results, Death Reports in Other Categories).
- 17% (95% CI16–19%) missed deaths, with estimated total death reports as denominator; 7,951 reports reviewed across term-specific samples; 44 of62 useful terms reviewed completely (Results; Statistical Analysis).

## Methods and limits

- Retrospective narrative review after proprietary Device Events keyword selection; MAUDE coverage31Dec1991–30Apr2020. One of two authors read each report to determine whether death occurred; the methods do not report independent double coding or agreement.
- The 70-term selection reduced to62 after terms with no identified deaths were excluded. All reports were reviewed for44 terms; the remaining18 used samples chosen to yield confidence-interval width below5percentagepoints.
- The main extrapolation applies the1,000-report sample share to138,996 keyword-positive reports in other categories. It does not estimate deaths in reports without those search terms, unreported events, unique patients or device-caused mortality.
- Search-thesaurus reproducibility is restricted: complete terms are available to bona fide researchers on reasonable request, while the thesaurus is described as a trade secret. Funding and author/vendor relationships should be retained.
