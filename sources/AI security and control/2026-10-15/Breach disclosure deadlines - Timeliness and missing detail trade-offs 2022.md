---
type: source
kind: paper
title: "Are there trade-offs with mandating timely disclosure of cybersecurity incidents? Evidence from state-level data breach disclosure laws"
author: ["Ashraf, Musaib","Jiang, John (Xuefeng)","Wang, Isabel Yanyan"]
issued: 2022-11
publisher: "The Journal of Finance and Data Science"
link: "http://dx.doi.org/10.1016/j.jfds.2022.08.001"
doi: "10.1016/j.jfds.2022.08.001"
accessed: 2026-10-15
license: "CC BY-NC-ND 4.0"
tier: 1
areas: ["AI security and control"]
topics: ["Incident report fields and coding reliability"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Are there trade-offs with mandating timely disclosure of cybersecurity incidents? Evidence from state-level data breach disclosure laws

**Provenance.** Read the 12-page published article from the author's [open PDF](https://pubs.musaibashraf.com/Ashraf_Jiang_and_Wang_2022.pdf), especially §§2–3, Tables 2–5 and Appendix A. DOI helper verified matching title/byline. SSRN 4068575 is the preprint version, not another work. Helper's license field is a generic Elsevier TDM URL; the PDF explicitly grants CC BY-NC-ND 4.0, used here. Full text: Breach disclosure deadlines - Timeliness and missing detail trade-offs 2022 - Full text.

**Who is behind it.** Michigan State University business researchers. Acknowledgments name Plante Moran Fellowship, Eli Broad Professorship, Deloitte/Michael Licata Professorship and Broad College support; authors declare no relevant financial interests. This is an observational accounting study, not a forensic audit.

## Facts

- Audit Analytics supplied 804 disclosed incidents from 2010–2020; exclusions leave 325 descriptive and 240 full-model observations (Table 2, p.206). The paper states "the majority of observations" lack breached-record counts (§2.1, p.206). Original authors' sample construction. ^f1
- Disclosure detail means whether a notice describes both how the attack happened and what leaked; "BREACH_DETAILS equals one" under that condition (§2.1, p.204; Appendix A). Original operational definition, not measured factual accuracy. ^f2
- Mean discovery-to-disclosure interval is 52.37 days; 76% of 325 notices contain the coded details (Table 2/§3.1, pp.206–207: "76 percent"). Original descriptive findings, published 2022. ^f3
- Full-model deadline coefficients are −0.8982 for ln(1+days) and −0.4386 for the binary detail outcome, N=240 (Table 3, p.208: "−0.8982"). Both p≤0.01; original regression estimates, published 2022. ^f4

## Views

- Authors propose rapid initial notification followed by a fuller report on a longer deadline (Introduction, p.204), reasoning from the timeliness/detail association and market reactions. This policy inference is not a tested two-stage intervention. ^v1

## Summary

Explicit state deadlines are associated with earlier disclosure and fewer substantive details. The study offers evidence for a staged-reporting design but does not count later corrections, increased victim estimates or proven errors in first notices. Its completeness proxy cannot distinguish an accurate sparse notice from a detailed false explanation.

The paper describes the log-time coefficient as 89.82% faster and the detail coefficient as 57.71% below the descriptive mean. Those are the authors' interpretations. The former is a linear percentage reading of a log coefficient; exponentiating gives approximately 59.3% lower 1+days, conditional on the model. The latter is a 43.86-percentage-point linear-probability estimate divided by 76%, not 58% of all notices being incorrect. Neither headline is a revision rate.

## Key numbers

- 804→325→240 observations, 2010–2020 (Table 2; ^f1).
- 52.37 days and 76% detail prevalence, descriptive N=325 (Table 2; ^f3).
- −0.8982 log-time; −0.4386 probability, full-model N=240 (Table 3; ^f4).

## Methods and limits

Staggered state-law difference-in-differences; state/industry/year effects, state-clustered errors, stacked and dynamic sensitivity analyses. Headquarters state proxies affected residents' legal exposure; 370 incidents lack outcome data, then additional control/singleton exclusions apply. Few incidents repeat by firm. No direct testing of detail accuracy, revision frequency or counterfactual harm. Its description of the 2022 SEC proposal is historical framing, not current legal guidance.
