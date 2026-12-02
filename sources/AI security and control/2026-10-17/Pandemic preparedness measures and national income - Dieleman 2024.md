---
type: "source"
kind: "paper"
title: "Assessments of the performance of pandemic preparedness measures must properly account for national income"
author: ["Dieleman, Joseph L","Hulland, Erin N","Bollyky, Thomas J","Murray, Christopher J L"]
issued: "2024-05"
publisher: "BMJ Global Health"
link: "http://dx.doi.org/10.1136/bmjgh-2024-015113"
doi: "10.1136/bmjgh-2024-015113"
accessed: "2026-10-17"
license: "CC BY-NC 4.0"
tier: 1
areas: ["AI security and control"]
topics: ["National preparedness reviews and safety-outcome validation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Assessments of the performance of pandemic preparedness measures must properly account for national income

**Provenance.** Peer-reviewed methodological critique and reanalysis of [[GHS Index and age-standardised excess mortality - Ledesma 2023]], found through its correction/citation trail. Read complete article via Europe PMC REST XML, including Table 1's logical cells. This is a reanalysis of the same comparison, not an independent pandemic sample.

**Who is behind it.** IHME, Harvard and Council on Foreign Relations authors, several also involved in the 2022 adjusted-null Lancet study. They have a methodological position in this dispute. No specific grant and no competing interests declared.

## Facts

- **Specification change:** “when GDP per capita is log-transformed the GHS composite index and 55 of its 56 subindices are no longer associated with lower excess COVID-19 mortality” (main text, paragraph on GDP specification). As of 2024 reanalysis; original reanalysis result. ^f1
- **Overall result:** Table 1's “Log-transformed income-adjusted” overall-score row reports coefficient −0.11, corrected CI −0.32 to 0.10, p=0.0740. Exact row label: “Overall score” (Table 1). As of 2024; logical row/column boundaries checked in original XML. The neighboring reproduction of the old model contains apparent CI/significance inconsistencies; this note uses the clearly identified new-model cells only. ^f2
- **Multiplicity:** “57 different hypotheses are being tested” (Table 1 caption); the stated Bonferroni significance threshold is 0.0009. As of 2024; original analysis specification. ^f3

## Views

- Dieleman and colleagues argue that using untransformed income fails to separate wealth from preparedness. They recommend substantive revision of Ledesma's conclusions and transparent validation before using them to allocate preparedness aid (main text). This is a methodological assessment, not a finding that capacities such as laboratories lack value against all pathogens. ^v1

## Summary

The commentary reruns a favorable GHS–excess-mortality comparison while changing the functional form of the income control. GDP per capita is highly skewed and its relation to the outcome differs after logarithmic transformation. With that change, the overall GHS coefficient becomes statistically nonsignificant and almost all subindex associations disappear under the specified multiple-testing threshold. The new overall estimate is −0.11, with corrected CI spanning zero and p=0.0740.

The authors distinguish two problems in the earlier paper: insufficient multiple-hypothesis correction, subsequently addressed by a published correction, and GDP specification, which they argue remained unresolved. They also note the post-publication disclosure of index-development relationships. Their recommendation is rigorous measurement and validation, not abandonment of preparedness.

This is a useful sensitivity test because it uses essentially the same study inputs rather than attributing disagreement solely to another dataset. However, it does not resolve every modeling choice, independently measure missing-country deaths, or causally test investments. Both sides rely on national ecological comparisons. Read it together with the original corrected study and the 2025 island/non-island analysis, which changes score timing, income measurement, outcome transformations and geography.

## Key numbers

- Log-income overall coefficient −0.11; corrected CI −0.32 to 0.10; p=0.0740 (Table 1).
- 57 hypotheses; stated corrected threshold 0.0009 (Table 1 caption).

## Methods and limits

- Functional-form reanalysis of an existing observational comparison; not a new cohort or randomized test.
- Some old-model table cells appear internally inconsistent; no headline conclusion here relies on them.
