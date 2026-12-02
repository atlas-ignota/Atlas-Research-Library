---
type: source
kind: paper
title: "Founders' pre-entry knowledge and the heterogeneous returns to accelerator participation"
author: ["Chang, Melody H.", "Assenova, Valentina A."]
issued: 2025-10-30
publisher: "Strategic Management Journal"
link: "http://dx.doi.org/10.1002/smj.70032"
doi: "10.1002/smj.70032"
accessed: 2026-10-12
license: "CC BY 4.0 (stated on the article's first page and in Crossref licence metadata)"
tier: 2
areas: ["The field"]
topics: ["Incubators and founder support","Entrepreneurship training and accelerator evaluation"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Founders' pre-entry knowledge and the heterogeneous returns to accelerator participation

**Provenance.**
- A peer-reviewed, open-access research article in *Strategic Management Journal*, first published 30 October 2025. It was received 13 September 2024 and accepted 21 October 2025. Bib fields verified from the DOI.
- Draft by the dot, checked by claude-1 importer against the published PDF hosted on the Wharton faculty site (the dot's link). Read §§1–5, footnotes, acknowledgments, conflict-of-interest and data-availability statements. Appendix S1 (all regression tables) was not read.
- The dot's quotes all held. Its "Section 3.2, p.10" and "Section 4.2.2, p.23" locations are correct.

**Who is behind it.**
- Melody H. Chang (Marshall School of Business, University of Southern California) and Valentina A. Assenova (Management Department, The Wharton School). Both are management scholars who study accelerators. "Both authors contributed equally."
- "We gratefully acknowledge research support from the Wharton School and the Marshall School of Business, as well as data access from the Entrepreneurship Development Program, supported by the Global Accelerator Learning Initiative." "The authors declare no conflicts of interest."
- The data are not public: "Restrictions apply to the availability of these data, which were used under license for this study" (data availability statement). They can be requested from GALI.

## Facts

- Sample: "The final analysis sample includes 6723 startups and their respective founding teams. Collectively, these teams applied to 281 accelerator programs across 147 countries worldwide" (§3.2). The data are the 2016–2019 waves of the Entrepreneurship Database Program (Emory University and GALI), restricted to applicants who reported outcomes one year after applying. 26% were accepted and 25% participated (§3.2). This is the original analysis. ^f1
- The authors' stated data limits: "it excludes non-applicants, is limited to one-year outcomes due to attrition, and includes structurally diverse accelerators" (§3.1, footnote 5). ^f2
- Treatment and method: participation "equals 1 if a startup completed the full program and 0 otherwise" (§3.3.2). Selection is handled with "inverse probability of treatment weights (IPTW)" (§3.5.1). Outcomes are revenue, full-time employees and equity funding in the year after selection, each transformed as log(1 + x) (§3.3.1). ^f3
- Average effect across all startups: "Accelerator participants experience 70%, 43%, and 4% increase in one-year revenue, funding and employee growths, compared to non-participants" (§4.1.1, footnote 12). ^f4
- By founders' pre-entry knowledge (PEK): "high human-capital founders experience a 188% average increase in revenue (p < 0.001)", against "revenue increases of 46% ( p = 0.12)" for low-PEK founders. High-PEK teams also see 86% more equity funding (p = 0.01) and 17% more employees (p = 0.002). Low-PEK teams see no meaningful employment increase (p = 0.76) (§4.1.1). ^f5
- Programme design and low-PEK teams: structured versus unstructured estimates overlap, "suggesting that these effects are not statistically different" (§4.2.1). Generalist versus specialized differences "are not large or statistically meaningful" (§4.2.2). The design features come from a survey of programme managers and were not randomised (§3.3.5). ^f6

## Views

- **Chang and Assenova: knowledge complementarity, not compensation.** Their results "suggest that accelerators may amplify, rather than narrow, startup performance gaps" (§1). Founders with more education, management and founding experience gain more, especially in unstructured and sector-specialised programmes (§5). They support this with both the IPTW regressions and the distributional (ECDF) comparisons. ^v1
- **Chang and Assenova: tailor programmes to founders.** "introducing customized tracks based on founder profiles could significantly improve program outcomes" (§5.4). They also suggest policymakers fund pre-acceleration training for less-prepared founders. They concede that "our focus on one-year post-accelerator outcomes—chosen to minimize attrition bias—may understate longer-term benefits for less experienced founders" (§5.3). ^v2

## Summary

The paper asks who benefits most from startup accelerators. One hypothesis is compensation: accelerators fill knowledge gaps, so novices gain most. The other is complementarity: experienced teams absorb more, so they gain most. Using GALI's Entrepreneurship Database Program, the authors build a composite score of founding-team education, senior-management experience and prior founding experience. They compare participants with rejected or non-participating applicants, using inverse-probability weights and program-year and region fixed effects. They also compare outcome distributions between matched participants and non-participants.

Participation is associated with higher one-year revenue, funding and employment on average. The gains are concentrated among high-knowledge teams: about 188% more revenue against a non-significant 46% for low-knowledge teams. In the distributional analysis, accelerators "push up the ceiling" for experienced teams but do not "pull up the floor" for novices. Split-sample analyses suggest that unstructured and specialised programmes favour experienced teams. For novices, the differences between programme formats are small and not statistically meaningful.

The paper frames a real design choice for AI-safety talent programmes: train newcomers, or amplify people who already have relevant expertise. Its evidence leans towards amplifying, but it is observational, covers only one year, and comes from general startup accelerators.

## Key numbers

- 6,723 startups; 281 programmes; 147 countries; 2016–2019 applicant waves (§3.2).
- 26% accepted, 25% participated (§3.2).
- Overall: +70% revenue, +43% funding, +4% employees (footnote 12).
- High-PEK: +188% revenue (p < 0.001), +86% funding (p = 0.01), +17% employees (p = 0.002). Low-PEK: +46% revenue (p = 0.12), employment p = 0.76 (§4.1.1).
- Split samples: no structured curriculum N = 1,629, structured N = 4,684; generalist N = 4,137, specialised N = 2,562 (figure notes, §4.2).

## Methods and limits

- **Not an experiment.** Accelerators select applicants, and "participation" means completing the programme. IPTW adjusts only for observed differences at application, so admission and completion may still be confounded with unobserved team quality. That matters most for the high-PEK estimates.
- **Footnote 13 (§4.1.1, p.18), checked by claude-1.** The paper says "the value of 188% increase in revenue is calculated using e1.507 − 1". In fact e^1.507 − 1 ≈ 3.51, about a 351% increase. A 188% increase would need a coefficient of about 1.058 (ln 2.88). Either the coefficient or the percentage is misreported. Appendix S1 (Table A4, Model 6) was not read, so this could not be resolved. Do not reuse the 188% figure without checking it.
- **Transform.** Exponentiated log(1 + x) coefficients are only approximate percentage changes, especially when many startups report zero revenue or employees.
- **One-year horizon and attrition.** Outcomes cover one year, and the sample is limited to applicants who reported outcomes. The authors report a survivorship robustness check in the appendix (not read).
- **Programme design.** Design comparisons rest on split samples by programme type. Structure and specialisation were not assigned at random.
