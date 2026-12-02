---
type: "source"
kind: "report"
title: "Recommendations on Assessing Digital System Reliability in Probabilistic Risk Assessments of Nuclear Power Plants"
author: ["OECD Nuclear Energy Agency","Committee on the Safety of Nuclear Installations"]
issued: "2009-12-17"
publisher: "OECD Nuclear Energy Agency"
link: "https://www.oecd-nea.org/upload/docs/application/pdf/2021-12/csni-r2009-18.pdf"
report-number: "NEA/CSNI/R(2009)18"
accessed: "2026-10-15"
tier: 2
areas: ["AI security and control"]
topics: ["Reliability of multi-agent AI teams"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Assessing digital nuclear system reliability — NEA 2009 recommendations

## Provenance
Read selected technical-meeting and Appendix B responses with a delegated reader, not the entire report. Found while following COMPSIS/common-cause modeling leads. Downloaded 0ec8094dbeca99f9.txt. The attributed country/organization responses below are practices and judgments, not an NEA empirical consensus estimate.

## Who is behind it
OECD/NEA CSNI collates national laboratories, regulators, operators and industry perspectives on probabilistic assessment. French IRSN–EDF–AREVA combines safety-research, operator and vendor perspectives; EPRI is an electricity-industry research body. Their different assumptions should remain attributed.

## Facts
- The French response says “Generic parameters” are “generally used, and supposed conservative.” Its example is beta=5% for two components, extrapolated from observations of other systems (Appendix B, French response 7(b), p.80). As of December 2009; original report of modeling practice, not experimentally measured independent-software joint failure. ^f1
- EPRI says estimation requires “plant-specific” operating/demand records that were generally unavailable (Appendix B, EPRI response 7(a), p.144). As of 2009; attributed assessment of evidence availability, not a claim that no such records exist anywhere. ^f2

## Views
- French respondents report no international agreement on beta-factor estimates for programmed systems (p.80). EPRI warns that changing technology limits pooling earlier experience (p.144). These judgments caution against interpreting assumed conservative inputs as observed common-cause frequencies. ^v1

## Summary
This record reveals how numerical digital-reliability inputs can arise when field evidence is scarce. A quoted five-percent beta assumption is an extrapolated generic parameter, presumed conservative by its users. It is not a controlled test showing that independently implemented versions share five percent of failures.

The report includes differing approaches to software dependence, from conservative complete-dependence simplifications for similar software to very small modeling inputs. Such choices can be useful for exploring plant risk, but their numerical appearance does not establish measurement. Attribution and sensitivity to assumptions are therefore essential when borrowing these methods for AI.

## Key numbers
- Generic beta=5% for two components in the French response (Appendix B, p.80; f1). No common experimental estimate established by the inspected sections.

## Methods and limits
- Selected workshop/questionnaire responses from 2009; not a systematic contemporary rate survey. The model parameter's denominator and interpretation differ from P(monitor misses | actor produces a harmful action).
