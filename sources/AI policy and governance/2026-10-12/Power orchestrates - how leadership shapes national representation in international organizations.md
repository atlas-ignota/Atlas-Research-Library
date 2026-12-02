---
type: source
kind: paper
title: "Power orchestrates: how leadership shapes national representation in international organizations"
author: ["Chen, Jidong", "Gui, Tianhan", "Wang, Lei"]
issued: 2025-11-18
publisher: "Political Science Research and Methods"
link: "https://doi.org/10.1017/psrm.2025.10056"
doi: "10.1017/psrm.2025.10056"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 2
areas: ["AI policy and governance"]
topics: ["Design and performance of international organisations"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Power orchestrates: how leadership shapes national representation in international organizations

**Provenance.**
- A peer-reviewed article in *Political Science Research and Methods*. It was received 2 April 2025, accepted 11 September 2025 and published online 18 November 2025. It is open access under CC BY 4.0.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the full published PDF from Cambridge Core with `fetch-source`. The importer read all main sections (§§1–5), Tables 2–9, the acknowledgements and the funding statement. The online appendix was not read.
- The importer checked all 17 quotes in this note against that text; all are verbatim. The draft's five quotes held.

**Who is behind it.**
- Jidong Chen, Tianhan Gui and Lei Wang (School of Public Policy and Management, Tsinghua University) are co-first authors.
- Funding: "We acknowledge the support from the National Natural Science Foundation of China (grant numbers: 72104125, 72474115, 72074133)." No competing-interest statement was seen. Replication material is on Harvard Dataverse.
- The authors take care to separate staffing patterns from claims about staff conduct (^v2).

## Facts

- **Data.** The authors use "an original dataset of 25 United Nations system agencies from 1996 to 2022" (Abstract).
  - Staffing comes from UN CEB personnel statistics. "The data covers staff employed for durations of one year or longer", and "the data excludes consultants" (§4.1).
  - Leadership counts "both executive leaders of the organization and their deputies" (§4.1).
  - The average leadership score is 0.014 (§4.1). ^f1
- **Main estimate.** The outcome is the yearly change in a country's logged professional staff count in an agency. Specifically, "the coefficient for leadership is 0.041 in column 1, significant at the 1% level, and changes slightly to 0.038 in column 2" (§4.3, Table 2; n = 94,069 with controls). For general-service staff the coefficients "are not significantly different from zero" (§4.3). The authors illustrate: "If the leadership continues for five years, the country would gain a total of 20 additional staff members, representing a 20% increase" (§4.3). ^f2
- **Robustness to alternative estimators.** Under two-stage and stacked difference-in-differences estimators "the leadership effects remain positive and statistically significant across different heterogeneity-robust estimations" (§4.4, Table 3). Event-study pre-period coefficients are near zero (§4.4). ^f3
- **Mechanisms, with proxies.**
  - Leadership is associated with higher voluntary contributions from the leader's country: coefficient 0.081, p < 0.05 (Table 4).
  - It is also associated with more media-coded cooperative events between the agency and that country (Table 5). The authors caution that these GDELT measures "are based on media coverage and therefore serve only as approximations of actual IO and country interactions" (§4.5).
  - Voluntary contributions for 1996–2001 are treated as earmarked by assumption (footnote 9). ^f4
- **Funding-model split.** The effect looks larger in agencies that rely more on voluntary funding (0.043 against 0.035), "although the difference between the two coefficients is not statistically significant" (§4.6, Table 6). ^f5
- **Developed and developing countries.** For developed countries the effect is significant over 1996–2022 and weakens after 2010. For developing countries it is significant only after 2010 (0.052, p < 0.01) (§4.6, Table 7). The two periods are estimated separately; no test of the difference is reported. ^f6
- **Spillovers.** Countries whose diplomatically connected partners (by UN General Assembly voting affinity) or regional partners hold leadership posts also gain professional staff (§4.7, Table 8). ^f7
- **Performance link (preliminary).** Matching staff-nationality concentration to the Lall (2023) performance index, the authors "successfully match performance indicators for 14 IOs" (102 observations). They find concentration negatively associated with performance, and state: "We therefore regard this result as only suggestive" (§4.8, Table 9). ^f8

## Views

- **Chen, Gui and Wang: leadership reallocates opportunity along national lines.** "Our findings suggest that staffing is shaped by national political relationships alongside, and not exclusively by, merit-based criteria" (§5). ^v1
- **The authors: this is not an accusation against individual staff.** "None of this impugns the professionalism of individual staff" (§5). They list as an open question "whether staffing changes translate into tangible policy influence in agenda-setting and implementation" (§5), so policy capture is not shown. ^v2
- **The authors' recommended safeguards.** They recommend "Greater transparency around earmarked contributions, clearer firewalls between externally sponsored placements and core hiring tracks", disclosure of sponsorships, unit-level reporting on nationality distributions and periodic review of concentration risks (§5). ^v3

## Summary

When a country's national becomes head or deputy head of a UN agency, does that country get more of the agency's professional jobs? Using a new dataset covering 25 UN-system agencies over 27 years, the authors find that it does. A leadership post is associated with roughly 4% faster yearly growth in the leader's country's professional staff in that agency, sustained for as long as the post is held. They find no such effect for locally hired support staff.

They point to two channels:
- Leaders' home countries give the agency more voluntary money.
- The agency and the home country interact more cooperatively, as coded from news reports.

Countries diplomatically or regionally close to the leader's country gain too. In recent years leaders from developing countries show the stronger effect. A small, preliminary analysis of 14 agencies finds that more nationally concentrated staffing goes with lower performance scores.

The paper bears on a future international AI institution: who holds the top posts may shape the nationality mix of the professional staff, through funding and engagement rather than through formal rules. Several things are not established:
- Leaders are not assigned at random.
- The mechanisms rest on proxies (contribution totals and media-coded events).
- Consultants and short-term staff are missing from the data.
- Nationality is used as a stand-in for political connection.

The authors explicitly leave open whether staffing shifts change policy.

## Key numbers

- 25 UN-system agencies, 1996–2022 (Abstract, §4.1).
- Leadership coefficient 0.041 (no controls) and 0.038 (controls), both p < 0.01; n = 113,301 and 94,069 (Table 2).
- Two-stage DiD 0.115; stacked DiD 0.035; both p < 0.01 (Table 3).
- Leadership → voluntary contributions 0.081, p < 0.05 (Table 4).
- Voluntary-reliant versus assessed-reliant agencies: 0.043 against 0.035; the difference is not significant (Table 6).
- Developing countries after 2010: 0.052, p < 0.01 (Table 7).
- Performance analysis: 14 IOs, 102 observations; coefficient on professional-staff concentration −8.650, p < 0.05 (Table 9).

## Methods and limits

- **Observational.** Leadership appointment is not random, and identification rests on parallel trends, checked with event-study pre-periods (^f3).
- **Proxy mechanisms.** The mechanisms use proxies and are not formal causal mediation (^f4).
- **Incomplete staff data.** Staff data exclude consultants and contracts under one year (^f1).
- **Untested subgroup differences.** Subgroup differences (funding model, periods) are not formally tested (^f5, ^f6).
- **Thin performance link.** The performance link rests on 14 agencies (^f8).
- **Outcome is composition.** The outcome is nationality composition, not staff behaviour or policy (^v2).
