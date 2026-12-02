---
type: "source"
kind: "report"
title: "An evaluation of effectiveness of USOAP-CMA"
author: ["Brazil"]
issued: "2016-08-30"
publisher: "International Civil Aviation Organization"
link: "https://www.icao.int/sites/default/files/Meetings/AMC/ArchivedAssembly/en/A39/WP/wp-261-290/wp_285_en.pdf"
accessed: "2026-10-17"
tier: 1
areas: ["AI security and control"]
topics: ["National preparedness reviews and safety-outcome validation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
report-number: "A39-WP/285, TE/118"
---

# An evaluation of effectiveness of USOAP-CMA

**Provenance.** Five-page Brazilian government submission to the 39th ICAO Assembly, found through a targeted EI/accident validation search; read in full. The official migrated URL works where legacy ICAO paths fail. Not a peer-reviewed journal article.

**Who is behind it.** Brazil presents the econometric analysis to advocate technical assistance, an EI target and funding for No Country Left Behind. It is a participating state's policy submission, with an institutional interest in strengthening the programme.

## Facts

- **Outcome:** “total number of accidents in 2010-2014 multiplied by 100,000 and divided by the number of departures” (§2.6(a), p.3). Original accident-rate definition using ICAO data; not fatalities per passenger or per aircraft. ^f1
- **Score timing:** “the effective implementation index of the country in 2015” (§2.6(c), p.3). Original predictor definition: the scores postdate the 2010–2014 accident window. ^f2
- **Reported association:** “causes a reduction of 0,503 in its regular aviation accident rate” (§3.4, p.4) is Brazil's interpretation of a one-percentage-point EI increase; the same paragraph states 5% significance. The causal interpretation exceeds what this cross-sectional design identifies. Table §3.1 reports 177 states and R²=0.124, but its PDF extraction misaligns rows and a visual table image was unavailable; recheck table-only values before reuse. No standard error is retained here. ^f3
- **Missing controls:** “this was not possible, due to the unavailability of data for all states of ICAO” (§2.7, p.3), referring to additional relevant explanatory variables. As of the 2016 study; original methodological limit. ^f4

## Views

- Brazil concludes that USOAP improved safety and recommends funded assistance from higher-EI to lower-EI states (§§3.4,4.3–6). It also asks ICAO to develop more robust evaluation methods. Its confidence is stronger than the design warrants. ^v1

## Summary

The working paper regresses a country accident rate on EI, GDP per capita and average aircraft-fleet age. Its outcome pools accidents and departures during 2010–2014, whereas EI is measured in 2015. The prose confirms the negative EI coefficient and 5% significance, a positive fleet-age relationship and nonsignificant GDP. The table reports 177 states and R²=0.124; those table-only values remain subject to the alignment caveat in Facts.

This is directly relevant empirical evidence about whether oversight compliance and safety outcomes co-vary. It is nevertheless a retrospective association: the score comes after the outcome period, and no out-of-sample prediction is attempted. Unobserved operational conditions, measurement differences, common causes and reverse timing remain possible. The paper's language about a score increase causing fewer accidents should be attributed to Brazil rather than treated as an identified programme effect.

The paper says an additional distinction between ICVM follow-ups and CSA audits did not produce a statistically significant difference, without detailed results (§3.5). It therefore does not establish that follow-up missions reduce accidents, even though they may improve compliance scores. The policy proposal is for technical assistance, targets and additional evaluation, not a documented randomized or quasi-experimental intervention.

## Key numbers

- 2010–2014 accident outcome; 2015 EI predictor (p.3).
- EI β −0.503, significant at 5% (p.4 §3.4). Table-only sample size and R² require visual rechecking.

## Methods and limits

- Cross-sectional OLS with GDP and fleet age; no independent identification of review effects.
- Accident rate uses departures as exposure; it differs from studies of fatalities or severity conditional on an accident.
