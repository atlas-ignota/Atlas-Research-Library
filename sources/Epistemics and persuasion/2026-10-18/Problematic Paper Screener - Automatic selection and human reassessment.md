---
type: "source"
accessed: "2026-10-18"
areas: ["Epistemics and persuasion"]
topics: ["Scientific publishing integrity and correction"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "The 'Problematic Paper Screener' automatically selects suspect publications for post-publication (re)assessment"
author: ["Cabanac, Guillaume","Labbé, Cyril","Magazinov, Alexander"]
issued: "2022-10-07"
publisher: "arXiv"
link: "http://arxiv.org/abs/2210.04895"
arxiv: "2210.04895"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 1
---

# The 'Problematic Paper Screener' automatically selects suspect publications for post-publication (re)assessment

**Provenance.** Read the entire one-page WCRI 2022 abstract deposited as [arXiv:2210.04895](https://arxiv.org/abs/2210.04895). bib verified on 2026-10-18. The text explicitly dates its results to October 2021; that is distinct from the May–June 2022 conference and October 2022 deposit. Parallel reader checked the arXiv CC BY 4.0 link. Full text: Problematic Paper Screener - Automatic selection and human reassessment - Full text.

## Who is behind it
Tool developers Guillaume Cabanac (University of Toulouse/IRIT/CNRS), Cyril Labbé (Université Grenoble Alpes/LIG/CNRS) and Alexander Magazinov (Yandex). They report their own platform's mechanism and yield, without an independent performance audit.

## Facts
- PPS uses fingerprint queries against Dimensions, followed by human assessment: "Peer judgement can then confirm (or refute) the status of suspect papers" (Method, p. 1). Original tool account, reported as of October 2021. ^f1
- The tortured-phrase screen used 276 fingerprints and retrieved 1,694 papers: "a set of 276 tortured phrases as fingerprint-queries" (Results, p. 1). Original October 2021 snapshot; retrieved papers are candidates for reassessment, not confirmed fraud. ^f2
- Other listed categories were 264 SCIgen, 11 Mathgen and four SBIR computer-generated texts: "N=264 SCIgen, 11 Mathgen, 4 SBIR" (Results, p. 1). Original October 2021 tool inventory; these are older text generators, not a measure of ChatGPT use. ^f3
- The public suspected-paper list contained 2,088 records; 744 were user-classified problematic and 1,344 awaited assessment: "744 have been classified as problematic by various users and 1344 are still waiting for human assessments" (Results, p. 1). Original October 2021 snapshot. The component counts above do not sum to 2,088; the abstract does not reconcile them. ^f4

## Views
- The developers present automatic retrieval plus peer judgment as a way to curate already published literature, and propose extending fingerprints to misidentified biological materials (Conclusion). No quantified confidence in individual labels or global completeness is supplied. ^v1

## Summary
PPS is a discovery-and-reassessment pipeline. Queries identify specific textual fingerprints in indexed papers; a public interface exposes the matching phrases, article links and existing PubPeer discussions so that people can assess them. Users can also propose new fingerprints. The mechanism therefore depends on both coverage of Dimensions' searchable text and continuing human work.

The October 2021 snapshot separates suspicious records from assessed problems. Of the reported public list of 2,088 candidates, 744 had been classified problematic and 1,344 were still awaiting assessment. Those figures describe a queue, not the precision of the automatic screen: unassessed records are not negatives, and the abstract supplies no blinded validation, unflagged comparison group or false-negative search.

The report is useful for understanding which work can be automated and which judgments remain human. Its generator counts concern SCIgen, Mathgen and SBIR, while tortured phrases are associated with automated synonymizing or paraphrasing. Neither category measures the share of all scientific research fabricated or written by contemporary LLMs. The brief abstract's separately listed component totals are not reconciled to its overall public-list count.

## Key numbers
- October 2021: 276 tortured-phrase fingerprints; 1,694 retrieved papers (f2).
- 2,088 public suspected records, 744 user-classified problematic, 1,344 awaiting assessment (f4).
- 264 SCIgen, 11 Mathgen, four SBIR texts (f3).

## Methods and limits
One-page conference abstract, not a validation study. No representative denominator, sensitivity, precision, adjudication agreement or retraction linkage is reported. Dates and outcome stages must travel with every count.
