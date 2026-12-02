---
type: source
kind: report
title: "An investigation of proposed techniques for quantifying confidence in assurance arguments"
author: ["Graydon, Patrick J.", "Holloway, C. Michael"]
issued: 2017-02
publisher: "Safety Science"
link: "http://dx.doi.org/10.1016/j.ssci.2016.09.014"
doi: "10.1016/j.ssci.2016.09.014"
report-number: "NASA/TM-2016-219195"
accessed: 2026-10-13
license: "https://www.elsevier.com/tdm/userlicense/1.0/"
tier: 1
areas: ["AI security and control"]
topics: ["Engineering assurance cases for AI safety","AI assistance for assurance cases and hazard analysis"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: journal-article
bib-checked: 2026-10-13
---

# Quantifying assurance confidence - Graydon and Holloway investigation

**Provenance.** NASA record and [technical memorandum](https://ntrs.nasa.gov/api/citations/20160006526/downloads/20160006526.pdf), §§3,5–8 and Appendix L. [2017 journal condensation](https://doi.org/10.1016/j.ssci.2016.09.014) is another version.

**Who is behind it.** NASA assurance researchers; NASA-funded methodological criticism.

## Facts

- Review identified "twelve candidate proposals (in fifteen papers)" (§3.1, printed p.4). As of May 2016; original literature selection. ^f1

## Views

- Authors require stronger validation before numerical confidence guides deployment; counterexamples show misleading aggregation despite plausible worked examples (§8). This critiques particular techniques, not probability theory. ^v1

## Summary

They reproduced available examples and changed evidence or assumptions to test whether calculations tracked consequential weaknesses. Some methods barely reacted to drastic loss of confidence in hazard identification. Precision can conceal unsupported judgments. They propose testing reproducibility and predictive validity.

## Key numbers

- Twelve proposals/fifteen papers (§3.1, ^f1).
- Appendix L: changing hazard-coverage confidence from 99.9% to 0.1% changed top confidence only approximately 90% to 86% (pp.87–90).

## Methods and limits

Non-systematic search and constructed counterexamples; not a measured field failure rate.
