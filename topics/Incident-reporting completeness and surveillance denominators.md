---
type: topic
title: "Incident-reporting completeness and surveillance denominators"
areas: ["AI security and control"]
updated: 2026-10-19
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Incident-reporting completeness and surveillance denominators

**Scope.** Medical and aviation reporting capture, lateness, relay losses and exposure denominators as precedents for AI incident learning. These are sector-specific estimates, not AI under-reporting rates. Neighbours include [[AI incident reporting regimes and precedents]], [[Protected incident reporting and verified corrective action]] and [[Public AI incident databases and coverage]]. Healthcare-cyber notification delays provide a further clock-definition precedent. Automated-driving reporting and manufacturer awareness are covered alongside the institutional analogies; [[Autonomous-vehicle incident reporting and permit enforcement]] covers the underlying duties.

## Overview

- **Hazell and Shakir report median under-reporting of 94% across their reviewed drug-surveillance studies; this is a medical estimate.** [Hazell et al. 2006 f2](../sources/AI%20security%20and%20control/2026-10-14/Under-reporting%20of%20adverse%20drug%20reactions%20-%20systematic%20review%20(Hazell%20and%20Shakir%202006).md)

- **Everhart and colleagues separate timely device reports, late reports and reports with missing or invalid dates.** [Everhart et al. 2025 f2](../sources/AI%20security%20and%20control/2026-10-14/Late%20adverse%20event%20reporting%20from%20medical%20device%20manufacturers%20(Everhart%20et%20al%202025).md)

- **FDA says MAUDE alone cannot establish incidence or causation; its AI-device list is also incomplete and public summaries omit much submission evidence.** [FDA list f1–f3](../sources/AI%20security%20and%20control/2026-10-19/FDA%20AI-enabled%20device%20list%20-%20denominator%20and%20public-evidence%20limitations.md) [U.S. Food and Drug Administration 2025 f2](../sources/AI%20security%20and%20control/2026-10-14/About%20MAUDE%20-%20FDA%20database%20limitations.md)

- **The ESP:VAERS report says its planned comparative evaluation did not run; its background capture claim is not a measured result.** [Lazarus et al. 2011 f2](../sources/AI%20security%20and%20control/2026-10-14/Electronic%20Support%20for%20Public%20Health%20-%20Vaccine%20Adverse%20Event%20Reporting%20System%20(ESP-VAERS)%20final%20report.md)

- **New Zealand uncrewed-aircraft users reported only 2.74% of reportable occurrences through the designated form in a 92-person survey.** [Walton et al. 2023 f2](../sources/AI%20security%20and%20control/2026-10-14/Safety%20Occurrence%20Reporting%20amongst%20New%20Zealand%20Uncrewed%20Aircraft%20Users%20(Walton%20and%20Henderson%202023).md)

- **Awareness can lag occurrence.** NTSB's BlueCruise investigation found Ford learned of the February 2024 San Antonio fatal crash nearly two weeks later and the March Philadelphia crash about a month later through outside sources. These are crash-awareness delays, rather than necessarily late filings after the order's legal notice trigger. [NTSB 2026 f1](../sources/AI%20security%20and%20control/2026-10-17/NTSB%20BlueCruise%20fatal-crash%20investigation%20-%20SGO%20reporting%20awareness%20gaps%202026.md).

## Facts

### Reporting comparisons already held in the library

| Finding | Source and strength |
|---|---|
| Hospital incident systems "captured only an estimated 14 percent" of patient harm; 2 of 18 deaths or permanent disabilities were reported; 62% of events went unreported because staff did not see them as reportable; none of the hospitals kept a list of what must be reported. | HHS OIG against an independent trigger-tool review of a random sample (293 events). [OIG f1, f2, f4, f5](../sources/AI%20security%20and%20control/2026-10-14/Hospital%20Incident%20Reporting%20Systems%20Do%20Not%20Capture%20Most%20Patient%20Harm%20(OIG%202012).md). |
| "The median under-reporting rate across the 37 studies was 94%" for adverse drug reactions; 85% even for specific serious reactions. | Systematic review; abstract only read. [Hazell f2, f4](../sources/AI%20security%20and%20control/2026-10-14/Under-reporting%20of%20adverse%20drug%20reactions%20-%20systematic%20review%20(Hazell%20and%20Shakir%202006).md). |
| A voluntary wildlife-strike system held 10.7–21% of strikes, by matching airline and airport logs against the national database. | Database managers' record linkage; abstract only. [Wright f3, f4](../sources/AI%20security%20and%20control/2026-10-14/Percentage%20of%20Wildlife%20Strikes%20Reported%20Under%20a%20Voluntary%20Reporting%20System%20(Wright%20and%20Dolbeer%202005).md). |
| Under a 30-day legal deadline, 71.0% of 4.4 million manufacturer device reports were on time, 13.6% late (9.1% by over six months), 15.5% had missing or invalid dates; three manufacturers accounted for over half of late reports. | Cross-sectional BMJ study by critics of FDA oversight. The clock starts at a producer-declared awareness date. [Everhart f1–f3](../sources/AI%20security%20and%20control/2026-10-14/Late%20adverse%20event%20reporting%20from%20medical%20device%20manufacturers%20(Everhart%20et%20al%202025).md). |
| The UK's 2004 birdstrike mandate "reversed" a decline in reporting completeness, with losses mainly in the relay from airline safety departments to the regulator. But "There was no independent benchmark". The EU's 2014 occurrence regulation raised report volume and made reports "approximately 10% more complete", while mandatory-field workload dampened motivation to report. | Regulators assessing their own schemes, using proxies. [CAA f3, f5, f6](../sources/AI%20security%20and%20control/2026-10-14/The%20Completeness%20and%20Accuracy%20of%20Birdstrike%20Reporting%20in%20the%20UK%20(CAA%20Paper%202006-05).md); [EU 376/2014 evaluation f3, f6, f8](../sources/AI%20security%20and%20control/2026-10-14/Evaluation%20of%20Regulation%20(EU)%20No%20376-2014%20on%20occurrence%20reporting%20in%20civil%20aviation%20(SWD%202021-30).md). |
| Self-reporting of air traffic errors "was subject to intentional manipulation". After confidential and automated channels were added, reported errors rose 53% in a year, and about half of confidential reports described events missing from the official database. | DOT Inspector General audit, with FAA's rebuttal. [DOT OIG f1, f2, f4](../sources/AI%20security%20and%20control/2026-10-14/FAA%20Efforts%20To%20Track%20and%20Mitigate%20Air%20Traffic%20Losses%20of%20Separation%20(DOT%20OIG%20AV-2013-046).md). |

### Public access and mandatory records

- **Healthcare Purchasing News (2019-03-08).** "Since 2016, at least 1.1 million incidents have flowed into the internal 'alternative summary reporting' repository, instead of being described individually in the widely scrutinized public database known as MAUDE". The source is KHN, repeated by HPN. [Healthcare Purchasing News 2019 f1](../sources/AI%20security%20and%20control/2026-10-14/Hidden%20FDA%20reports%20detail%20harm%20caused%20by%20scores%20of%20medical%20devices%20(KHN%202019).md)

### Denominators, causality and rate interpretation

- **U.S. Food and Drug Administration (2025-12-08).** "The incidence, prevalence, or cause of an event cannot be determined from this reporting system alone due to under-reporting of events, inaccuracies in reports, lack of verification that the device caused the reported event, and lack of information about frequency of device use" (Limitations). FDA gives no under-reporting rate. [U.S. Food and Drug Administration 2025 f2](../sources/AI%20security%20and%20control/2026-10-14/About%20MAUDE%20-%20FDA%20database%20limitations.md)

- **Guzzetti et al. (2013-04-16).** The consequence for trends: "it is unclear whether increases in reported strikes are due to increases in actual strikes or increased reporting. Similarly, it is unclear whether any decreases in strike reports are a result of achieving program goals or a lack of industry reporting" (p. 6). [Guzzetti et al. 2013 f2](../sources/AI%20security%20and%20control/2026-10-14/FAA's%20Progress%20and%20Challenges%20in%20Advancing%20Safety%20Oversight%20Initiatives%20(OIG%20testimony%20CC-2013-013).md)

- Mendeloff and colleagues’ abstract estimates refinery Tier 1 and Tier 2 rates of .12 and .26 per hundred employees. Its warning about inadequate facility-level statistical power rests on assembled estimates, not a complete census; full methods were inaccessible. [Mendeloff f1, v1](../sources/AI%20security%20and%20control/2026-10-15/Evaluation%20of%20API%20RP%20754%20process%20safety%20indicators%20-%20Mendeloff%202013.md)
- ICAO's Safety Management Manual advises normalizing safety indicators where appropriate, such as per 1,000 movements, because activity changes can distort raw counts. The guidance distinguishes process measures from observed precursor outcomes; it supplies a measurement-design precedent rather than evidence that any particular AI reporting denominator is complete. [ICAO safety indicators f1](../sources/AI%20security%20and%20control/2026-10-15/ICAO%20Safety%20Management%20Manual%20-%20Exposure%20and%20precursor%20indicators%202018.md)
- The 2006–2017 mining study operationalizes near misses as serious legally reportable noninjury occurrences, including unplanned explosions and hoisting failures. Its 24,910-establishment dataset therefore concerns defined hazards rather than all minor mistakes; reporting norms and underreporting remain limits when interpreting precursor associations or transferring them to AI. [Mining precursor definitions f2](../sources/AI%20security%20and%20control/2026-10-15/Lagging%20or%20leading%20-%20Mining%20precursors%20and%20fatal%20events%202020.md)
- NRC screened 165 licensee event reports for its 2024 precursor programme, initially excluding 141 and selecting 24 for analysis. Nine precursor entries came through those reports and one through inspection; these report and plant-unit categories do not represent ten independent accident mechanisms. [NRC ASP annual report f1](../sources/AI%20security%20and%20control/2026-10-15/NRC%20Accident%20Sequence%20Precursor%20Program%20-%202024%20Annual%20Report.md)

- NHTSA's 2022 Level 2 summary warns that manufacturer crash reporting depends on when the manufacturer becomes aware. Telemetry capability and consumer notices differ across firms; the mandate's reported crash counts therefore do not establish full capture or directly comparable safety performance. [NHTSA 2022 f5](../sources/AI%20security%20and%20control/2026-10-17/NHTSA%20Level%202%20ADAS%20crash%20reporting%20summary%20-%20June%202022.md).

- FDA's September 2026 AI-device list explicitly disclaims completeness and says public summaries omit most application information. Absent public clinical evidence therefore does not prove absence from the confidential submission, and publication/list cutoffs can differ from authorization cutoffs [FDA list f1–f3](../sources/AI%20security%20and%20control/2026-10-19/FDA%20AI-enabled%20device%20list%20-%20denominator%20and%20public-evidence%20limitations.md).

### Medical surveillance and event ascertainment

- **Alatawi et al. (2017-05-09).** Results: "roughly 0.01% to 44% of statin events were reported". "Biological (0.002% to >100%) and NTI (20% to >100%) drugs had relatively higher reporting rates. Roughly 20% to 33% of the minimum number of expected serious events were reported with biologics and NTI drugs" (abstract). NTI means narrow-therapeutic-index drugs. [Alatawi et al. 2017 f2](../sources/AI%20security%20and%20control/2026-10-14/Empirical%20estimation%20of%20under-reporting%20in%20FAERS%20(Alatawi%20and%20Hansen%202017).md)

- **Barrow et al. (2005-12).** Comparing English Hospital Episode Statistics coded as drug-induced with Yellow Card reports, "Twenty types of ADR were included and between them there was a wide spread of overall ratios (range 0-130%)" (abstract, Results). [Barrow et al. 2005 f1](../sources/AI%20security%20and%20control/2026-10-14/Hospital%20drug-induced%20disorders%20vs%20spontaneous%20ADR%20reports%20(Barrow%20et%20al%202006).md)

- **Rosenthal et al. (1995-12).** Method: "Reporting sensitivity was calculated as the ratio of the rates at which events were reported to each passive surveillance system (numerator) and occurred in controlled studies (denominator)". The two systems are MSAEFI, which covered public-sector clinics, and VAERS (abstract). [Rosenthal et al. 1995 f1](../sources/AI%20security%20and%20control/2026-10-14/Reporting%20sensitivities%20of%20two%20passive%20surveillance%20systems%20for%20vaccine%20adverse%20events%20(Rosenthal%20and%20Chen%201995).md)

- **Alemzadeh et al. (2016-04-20).** Misclassification inside a mandatory system: "We identified 160 adverse events (1.5%) that included some kind of patient injuries but were reported as a 'Malfunction' or 'Other.'" (Results). [Alemzadeh et al. 2016 f2](../sources/AI%20security%20and%20control/2026-10-14/Adverse%20Events%20in%20Robotic%20Surgery%20-%2014%20Years%20of%20FDA%20Data%20(Alemzadeh%20et%20al%202016).md)

- **U.S. General Accounting Office et al. (1986-12-19).** Headline: GAO "found that 99 percent of the problems associated with the selected devices, including those that could or did cause injury, had not been reported to" FDA (p. 2). The final word FDA was verified against scanned printed p.2 on 15 October 2026. [U.S. General Accounting Office et al. 1986 f2](../sources/AI%20security%20and%20control/2026-10-14/Medical%20Devices%20-%20Early%20Warning%20of%20Problems%20Is%20Hampered%20by%20Severe%20Underreporting%20(GAO%201986).md)

- Handley and colleagues retrieve 429 candidate MAUDE matches through October 18, 2023, classifying 108 as potentially AI/ML-related, 173 unlikely and 148 indeterminate. Consensus review establishes possible contribution, without a clinical-use denominator or causal adjudication; many reports lack mechanism detail [Handley et al. f1–f5](../sources/AI%20security%20and%20control/2026-10-19/AI-related%20safety%20issues%20in%20FDA%20medical%20device%20reports%20-%20Handley%202024.md).
- The abstract-only ML-device analysis covers 266 reported safety events during 2015–October 2021 and attributes input problems to 82% within that selected sample. This is not a cleared-device cohort, installed-device rate or established AI-caused fraction [ML-device study f1–f2 and methods](../sources/AI%20security%20and%20control/2026-10-19/More%20than%20algorithms%20-%20ML%20medical%20device%20safety%20events%20-%20Lyell%202023.md).

### Reporting incentives and relay losses

- **Lopez-Gonzalez et al. (2009).** Attitudes found in the reviewed surveys of health professionals: "ignorance (only severe ADRs need to be reported) in 95%; diffidence (fear of appearing ridiculous for reporting merely suspected ADRs) in 72%; lethargy ... in 77%". Further, "insecurity (it is nearly impossible to determine whether or not a drug is responsible for a particular adverse reaction) in 67%; and complacency (only safe drugs are allowed on the market) in 47% of studies" (abstract). The percentages are shares of studies reporting each factor, not shares of clinicians. [Lopez-Gonzalez et al. 2009 f2](../sources/AI%20security%20and%20control/2026-10-14/Determinants%20of%20under-reporting%20of%20adverse%20drug%20reactions%20(Lopez-Gonzalez%20et%20al%202009).md)

### Independent detection and record comparisons

- **Classen et al. (2011-04).** Two methods "-voluntary reporting and the Agency for Healthcare Research and Quality's Patient Safety Indicators-fared very poorly compared to other methods and missed 90 percent of the adverse events" (abstract). [Classen et al. 2011 f1](../sources/AI%20security%20and%20control/2026-10-14/Global%20Trigger%20Tool%20shows%20adverse%20events%20may%20be%20ten%20times%20greater%20(Classen%20et%20al%202011).md)

- **U.S. Government Accountability Office (2011-10).** Serious events were among the unknown ones: "between the program's launch in July 2008 and June 2011, 74 out of 253 ATSAP reports that were classified as potentially hazardous did not appear in ATQA, accounting for 29 percent of these reports". In June 2011, "approximately one third of all ATSAP reports classified as potentially major events, and 42 percent of those classified as hazardous, did not appear in ATQA" (p. 41). [U.S. Government Accountability Office 2011 f2](../sources/AI%20security%20and%20control/2026-10-14/Aviation%20Safety%20-%20Enhanced%20Oversight%20and%20Improved%20Availability%20of%20Risk-Based%20Data%20(GAO-12-24).md)

- GAO reports historical OSHA audits’ greater-than-90% accuracy claim alongside worker interviews in only about half of 753 audits, often below the recommended sample. That accuracy is not sensitivity to all missing injuries; the narrative denominator also differs from an industry-coded table’s 752. [U.S. Government Accountability Office f1, f2](../sources/AI%20security%20and%20control/2026-10-15/GAO%20-%20Auditing%20employer%20injury%20and%20illness%20classification%202009.md)

- NTSB's BlueCruise investigation found Ford learned of the February 2024 San Antonio fatal crash nearly two weeks later and the March Philadelphia crash about a month later through outside sources. These are crash-awareness delays, rather than necessarily late filings after the order's legal notice trigger. [NTSB 2026 f1](../sources/AI%20security%20and%20control/2026-10-17/NTSB%20BlueCruise%20fatal-crash%20investigation%20-%20SGO%20reporting%20awareness%20gaps%202026.md).

### Unmeasured or misinterpreted capture claims

- **Lazarus et al. (2011).** The planned comparison with VAERS never ran: "due to restructuring at CDC and consequent delays in terms of decision making, it became impossible to move forward with discussions regarding the evaluation of ESP:VAERS performance in a randomized trial, and compare ESP:VAERS performance to existing VAERS and Vaccine Safety Datalink data. Therefore, the components under this particular Aim were not achieved" (Methods, Aim 3, p. 5). [Lazarus et al. 2011 f2](../sources/AI%20security%20and%20control/2026-10-14/Electronic%20Support%20for%20Public%20Health%20-%20Vaccine%20Adverse%20Event%20Reporting%20System%20(ESP-VAERS)%20final%20report.md)

### Aviation reporting populations and regimes

- **Dolbeer et al. (2023-06).** General aviation: "Strike reporting for aircraft at general aviation airports was estimated at less than 5 percent in the 1990s and early 2000s (Dolbeer et al. 2008, Dolbeer 2009)" (p. 14). This repeats earlier studies. [Dolbeer et al. 2023 f2](../sources/AI%20security%20and%20control/2026-10-14/Wildlife%20Strikes%20to%20Civil%20Aircraft%20in%20the%20United%20States%201990-2022%20(FAA%20Serial%20Report%2029).md)

- **Walton et al. (2023-01-12).** Headline: "85.72% of reportable safety occurrences went unreported by pilots, with only 2.74% of occurrences being selfreported by pilots using a CA005RPAS form" (abstract). Of 427 reportable occurrences, 14.28% were reported by any means, including internal systems (Table 4). [Walton et al. 2023 f2](../sources/AI%20security%20and%20control/2026-10-14/Safety%20Occurrence%20Reporting%20amongst%20New%20Zealand%20Uncrewed%20Aircraft%20Users%20(Walton%20and%20Henderson%202023).md)

- **Dolbeer (2015-05-07).** The 2009 decision: "given the positive trends in reporting rates and species identification coupled with the decline or stabilization in damage strikes, mandatory reporting was not recommended at that time (2009) to achieve the objectives of the database" (abstract). [Dolbeer 2015 f2](../sources/AI%20security%20and%20control/2026-10-14/Trends%20in%20reporting%20of%20wildlife%20strikes%201990-2013%20(Dolbeer%202015).md)

### Notification delay and reporting clocks

- Healthcare-cyber timing evidence is organized in [[Cyber incident notification clocks and enforcement]]; discovery-to-notification and breach-to-notification remain distinct clocks.

### Precursor validation and rare-event inference

- A Norwegian regulator-commissioned review of 174 documents reports that indicator reliability and demonstrated effects were not central themes, with the few main treatments of validity lacking empirical substantiation. This bounded 2009-onward review does not establish that no relevant studies existed; it distinguishes plausible precursor logic from demonstrated accident prevention. [High-risk indicator review f2](../sources/AI%20security%20and%20control/2026-10-15/Indicators%20in%20high-risk%20industry%20-%20SINTEF%20evidence%20review%202015.md)

### Reporting differs across operator populations

| Finding | Sources | Observation boundary |
|---|---|---|
| **Large professional operators can approach full reporting; the long tail does not.** <br>• Airline strike reporting rose to an estimated 91% by 2009–13 while reporting stayed voluntary. <br>• General aviation stayed below 5% in the 1990s and early 2000s. <br>• New Zealand's heaviest drone users often reported nothing. | [FAA29 f2, f4](../sources/AI%20security%20and%20control/2026-10-14/Wildlife%20Strikes%20to%20Civil%20Aircraft%20in%20the%20United%20States%201990-2022%20(FAA%20Serial%20Report%2029).md), [Walton f3](../sources/AI%20security%20and%20control/2026-10-14/Safety%20Occurrence%20Reporting%20amongst%20New%20Zealand%20Uncrewed%20Aircraft%20Users%20(Walton%20and%20Henderson%202023).md) | Database managers' summaries of earlier analyses, not read |

## Views

- **Hazell et al. (2006).** Hazell and Shakir conclude that the review "provides evidence of significant and widespread under-reporting of ADRs to spontaneous reporting systems" (abstract). They express no numeric confidence. They base this on the consistency of high rates across settings and methods. [Hazell et al. 2006 v1](../sources/AI%20security%20and%20control/2026-10-14/Under-reporting%20of%20adverse%20drug%20reactions%20-%20systematic%20review%20(Hazell%20and%20Shakir%202006).md)
- **Lazarus et al. (2011).** The report presents automated EHR-based detection as a way past low passive-reporting rates. It does not evaluate that claim against VAERS (f2). [Lazarus et al. 2011 v1](../sources/AI%20security%20and%20control/2026-10-14/Electronic%20Support%20for%20Public%20Health%20-%20Vaccine%20Adverse%20Event%20Reporting%20System%20(ESP-VAERS)%20final%20report.md)

- Wirtschafter warns that voluntary developer publication of selected notable misuse cases cannot provide a complete public picture; she recommends standardized reporting of attack duration and identification methods, without estimating how much misuse remains undiscovered. [Klein 2026 v1, v2](../sources/AI%20infrastructure%20security/2026-10-17/Is%20the%20AI%20existential%20threat%20real%20-%20Brookings%20misuse-reporting%20analysis%20(2026).md).

### Precursor validity and preventive-effect judgments

- The safety-triangle study's authors conclude that a fixed ratio across incident-severity categories is unrealistic: estimates depend on severity definitions and statistical adjustment. Their mine-data analysis supports studying specific warning categories, while providing no universal minor-event-to-catastrophe conversion or directly transferable AI incident ratio. [Heinrich triangle analysis v1](../sources/AI%20security%20and%20control/2026-10-15/Heinrich%20safety%20triangle%20-%20Yorio%20and%20Moore%202018.md)
- The 48-study leading-indicator review's authors judge the included designs inappropriate for establishing causality, citing weak internal validity and generalizability. The recorded reading covered the journal abstract and commissioned report summary, not the full journal article; positive associations therefore do not establish a general preventive effect from near-miss counting. [Leading-indicator review v1](../sources/AI%20security%20and%20control/2026-10-15/Leading%20safety%20indicators%20-%20Watkins%20evidence%20review%202025.md)

## Contradictions

- ESP:VAERS’ widely repeated background capture claim was not measured by its planned comparative trial: Aim 3 did not proceed. [Lazarus et al. 2011 f2](../sources/AI%20security%20and%20control/2026-10-14/Electronic%20Support%20for%20Public%20Health%20-%20Vaccine%20Adverse%20Event%20Reporting%20System%20(ESP-VAERS)%20final%20report.md)
- FDA’s database limitations expressly prevent treating passive report counts as incidence or comparative event rates. [U.S. Food and Drug Administration 2025 f2](../sources/AI%20security%20and%20control/2026-10-14/About%20MAUDE%20-%20FDA%20database%20limitations.md)

## Key numbers

| Measure | Quantity and boundary | Source |
|---|---|---|
| Drug-reaction under-reporting | Median 94%; IQR 82–98% in the review | [Hazell et al. 2006 f2](../sources/AI%20security%20and%20control/2026-10-14/Under-reporting%20of%20adverse%20drug%20reactions%20-%20systematic%20review%20(Hazell%20and%20Shakir%202006).md) |
| Hospital capture | About 14%; October 2008 Medicare sample | [U.S. Department of Health and Human Services et al. 2012 f1](../sources/AI%20security%20and%20control/2026-10-14/Hospital%20Incident%20Reporting%20Systems%20Do%20Not%20Capture%20Most%20Patient%20Harm%20(OIG%202012).md) |
| Device reports | 71.0% timely; 4.5% 31–180 days; 9.1% later; 15.5% undatable | [Everhart et al. 2025 f2](../sources/AI%20security%20and%20control/2026-10-14/Late%20adverse%20event%20reporting%20from%20medical%20device%20manufacturers%20(Everhart%20et%20al%202025).md) |

## Open questions

No directly matching existing Q-note was identified in this organizing pass.

## Gaps

None of these sector studies measures an AI incident-reporting capture rate. Abstract-only and secondary accounts retain their source-note limits; mandates, internal systems and national submissions have different denominators.

## Sources

- [FAA's Efforts To Track and Mitigate Air Traffic Losses of Separation Are Limited by Data Collection and Implementation Challenges](../sources/AI%20security%20and%20control/2026-10-14/FAA%20Efforts%20To%20Track%20and%20Mitigate%20Air%20Traffic%20Losses%20of%20Separation%20(DOT%20OIG%20AV-2013-046).md) · tier 1 · report · 2013
- [Fatal Crashes Between Vehicles Operating in Hands-Free Partial Automation Mode and Stationary Vehicles in San Antonio, Texas, and Philadelphia, Pennsylvania](../sources/AI%20security%20and%20control/2026-10-17/NTSB%20BlueCruise%20fatal-crash%20investigation%20-%20SGO%20reporting%20awareness%20gaps%202026.md) · tier 1 · report · 2026
- [Hospital Incident Reporting Systems Do Not Capture Most Patient Harm](../sources/AI%20security%20and%20control/2026-10-14/Hospital%20Incident%20Reporting%20Systems%20Do%20Not%20Capture%20Most%20Patient%20Harm%20(OIG%202012).md) · tier 1 · report · 2012
- [Lagging or leading? Exploring the temporal relationship among lagging indicators in mining establishments 2006–2017](../sources/AI%20security%20and%20control/2026-10-15/Lagging%20or%20leading%20-%20Mining%20precursors%20and%20fatal%20events%202020.md) · tier 1 · paper · 2020
- [Medical Devices: Early Warning of Problems Is Hampered by Severe Underreporting](../sources/AI%20security%20and%20control/2026-10-14/Medical%20Devices%20-%20Early%20Warning%20of%20Problems%20Is%20Hampered%20by%20Severe%20Underreporting%20(GAO%201986).md) · tier 1 · report · 1986
- [Percentage of Wildlife Strikes Reported and Species Identified Under a Voluntary Reporting System](../sources/AI%20security%20and%20control/2026-10-14/Percentage%20of%20Wildlife%20Strikes%20Reported%20Under%20a%20Voluntary%20Reporting%20System%20(Wright%20and%20Dolbeer%202005).md) · tier 1 · paper · 2005
- [Summary Report: Standing General Order on Crash Reporting for Level 2 Advanced Driver Assistance Systems](../sources/AI%20security%20and%20control/2026-10-17/NHTSA%20Level%202%20ADAS%20crash%20reporting%20summary%20-%20June%202022.md) · tier 1 · report · 2022
- [Trends in reporting of wildlife strikes with civil aircraft and in identification of species struck under a primarily voluntary reporting system, 1990-2013](../sources/AI%20security%20and%20control/2026-10-14/Trends%20in%20reporting%20of%20wildlife%20strikes%201990-2013%20(Dolbeer%202015).md) · tier 1 · report · 2015
- [U.S. Nuclear Regulatory Commission Accident Sequence Precursor Program 2024 Annual Report](../sources/AI%20security%20and%20control/2026-10-15/NRC%20Accident%20Sequence%20Precursor%20Program%20-%202024%20Annual%20Report.md) · tier 1 · report · 2025
- [Workplace Safety and Health: Enhancing OSHA's Records Audit Process Could Improve the Accuracy of Worker Injury and Illness Data](../sources/AI%20security%20and%20control/2026-10-15/GAO%20-%20Auditing%20employer%20injury%20and%20illness%20classification%202009.md) · tier 1 · report · 2009
- [Artificial intelligence related safety issues associated with FDA medical device reports](../sources/AI%20security%20and%20control/2026-10-19/AI-related%20safety%20issues%20in%20FDA%20medical%20device%20reports%20-%20Handley%202024.md) · tier 1 · paper · 2024
- [A scoping review of the evidence base for the performance of leading indicators for improving safety outcomes: Available evidence, implications for practice and future directions](../sources/AI%20security%20and%20control/2026-10-15/Leading%20safety%20indicators%20-%20Watkins%20evidence%20review%202025.md) · tier 2 · paper · 2025
- [Aviation Safety: Enhanced Oversight and Improved Availability of Risk-Based Data Could Further Improve Safety](../sources/AI%20security%20and%20control/2026-10-14/Aviation%20Safety%20-%20Enhanced%20Oversight%20and%20Improved%20Availability%20of%20Risk-Based%20Data%20(GAO-12-24).md) · tier 2 · report · 2011
- [Evaluation of process safety indicators collected in conformance with ANSI/API Recommended Practice 754](../sources/AI%20security%20and%20control/2026-10-15/Evaluation%20of%20API%20RP%20754%20process%20safety%20indicators%20-%20Mendeloff%202013.md) · tier 2 · paper · 2013
- [Examining Factors that Influence the Existence of Heinrich's Safety Triangle Using Site‐Specific H&S Data from More than 25,000 Establishments](../sources/AI%20security%20and%20control/2026-10-15/Heinrich%20safety%20triangle%20-%20Yorio%20and%20Moore%202018.md) · tier 2 · paper · 2017
- [Indikatorer på HMS i høyrisikoindustri: Litteraturstudie av nyere litteratur om bruk av indikatorer i høyrisikoindustri](../sources/AI%20security%20and%20control/2026-10-15/Indicators%20in%20high-risk%20industry%20-%20SINTEF%20evidence%20review%202015.md) · tier 2 · report · 2015
- [Is the AI existential threat real—and can regulatory action prevent it?](../sources/AI%20infrastructure%20security/2026-10-17/Is%20the%20AI%20existential%20threat%20real%20-%20Brookings%20misuse-reporting%20analysis%20(2026).md) · tier 2 · article · 2026
- [Late adverse event reporting from medical device manufacturers to the US Food and Drug Administration: cross sectional study](../sources/AI%20security%20and%20control/2026-10-14/Late%20adverse%20event%20reporting%20from%20medical%20device%20manufacturers%20(Everhart%20et%20al%202025).md) · tier 2 · paper · 2025
- [Safety Management Manual (SMM), Fourth Edition](../sources/AI%20security%20and%20control/2026-10-15/ICAO%20Safety%20Management%20Manual%20-%20Exposure%20and%20precursor%20indicators%202018.md) · tier 2 · book · 2018
- [Safety Occurrence Reporting amongst New Zealand Uncrewed Aircraft Users](../sources/AI%20security%20and%20control/2026-10-14/Safety%20Occurrence%20Reporting%20amongst%20New%20Zealand%20Uncrewed%20Aircraft%20Users%20(Walton%20and%20Henderson%202023).md) · tier 2 · paper · 2023
- [The Completeness and Accuracy of Birdstrike Reporting in the UK](../sources/AI%20security%20and%20control/2026-10-14/The%20Completeness%20and%20Accuracy%20of%20Birdstrike%20Reporting%20in%20the%20UK%20(CAA%20Paper%202006-05).md) · tier 2 · report · 2006
- [Under-Reporting of Adverse Drug Reactions: A Systematic Review](../sources/AI%20security%20and%20control/2026-10-14/Under-reporting%20of%20adverse%20drug%20reactions%20-%20systematic%20review%20(Hazell%20and%20Shakir%202006).md) · tier 2 · paper · 2006
- [Wildlife Strikes to Civil Aircraft in the United States, 1990–2022](../sources/AI%20security%20and%20control/2026-10-14/Wildlife%20Strikes%20to%20Civil%20Aircraft%20in%20the%20United%20States%201990-2022%20(FAA%20Serial%20Report%2029).md) · tier 2 · report · 2023
- ['Global Trigger Tool' Shows That Adverse Events In Hospitals May Be Ten Times Greater Than Previously Measured](../sources/AI%20security%20and%20control/2026-10-14/Global%20Trigger%20Tool%20shows%20adverse%20events%20may%20be%20ten%20times%20greater%20(Classen%20et%20al%202011).md) · tier 3 · paper · 2011
- [About Manufacturer and User Facility Device Experience (MAUDE) Database](../sources/AI%20security%20and%20control/2026-10-14/About%20MAUDE%20-%20FDA%20database%20limitations.md) · tier 3 · webpage · 2025
- [Adverse Events in Robotic Surgery: A Retrospective Study of 14 Years of FDA Data](../sources/AI%20security%20and%20control/2026-10-14/Adverse%20Events%20in%20Robotic%20Surgery%20-%2014%20Years%20of%20FDA%20Data%20(Alemzadeh%20et%20al%202016).md) · tier 3 · paper · 2016
- [Commission Staff Working Document: Evaluation of Regulation (EU) No 376/2014 on the reporting, analysis and follow-up of occurrences in civil aviation](../sources/AI%20security%20and%20control/2026-10-14/Evaluation%20of%20Regulation%20(EU)%20No%20376-2014%20on%20occurrence%20reporting%20in%20civil%20aviation%20(SWD%202021-30).md) · tier 3 · report · 2021
- [Comparison of hospital episodes with 'drug-induced' disorders and spontaneously reported adverse drug reactions](../sources/AI%20security%20and%20control/2026-10-14/Hospital%20drug-induced%20disorders%20vs%20spontaneous%20ADR%20reports%20(Barrow%20et%20al%202006).md) · tier 3 · paper · 2005
- [Determinants of Under-Reporting of Adverse Drug Reactions: A Systematic Review](../sources/AI%20security%20and%20control/2026-10-14/Determinants%20of%20under-reporting%20of%20adverse%20drug%20reactions%20(Lopez-Gonzalez%20et%20al%202009).md) · tier 3 · paper · 2009
- [Electronic Support for Public Health–Vaccine Adverse Event Reporting System (ESP:VAERS)](../sources/AI%20security%20and%20control/2026-10-14/Electronic%20Support%20for%20Public%20Health%20-%20Vaccine%20Adverse%20Event%20Reporting%20System%20(ESP-VAERS)%20final%20report.md) · tier 3 · report · 2011
- [Empirical estimation of under-reporting in the U.S. Food and Drug Administration Adverse Event Reporting System (FAERS)](../sources/AI%20security%20and%20control/2026-10-14/Empirical%20estimation%20of%20under-reporting%20in%20FAERS%20(Alatawi%20and%20Hansen%202017).md) · tier 3 · paper · 2017
- [FAA's Progress and Challenges in Advancing Safety Oversight Initiatives](../sources/AI%20security%20and%20control/2026-10-14/FAA's%20Progress%20and%20Challenges%20in%20Advancing%20Safety%20Oversight%20Initiatives%20(OIG%20testimony%20CC-2013-013).md) · tier 3 · testimony · 2013
- [Hidden FDA reports detail harm caused by scores of medical devices](../sources/AI%20security%20and%20control/2026-10-14/Hidden%20FDA%20reports%20detail%20harm%20caused%20by%20scores%20of%20medical%20devices%20(KHN%202019).md) · tier 3 · article · 2019
- [The reporting sensitivities of two passive surveillance systems for vaccine adverse events](../sources/AI%20security%20and%20control/2026-10-14/Reporting%20sensitivities%20of%20two%20passive%20surveillance%20systems%20for%20vaccine%20adverse%20events%20(Rosenthal%20and%20Chen%201995).md) · tier 3 · paper · 1995
- [List of Artificial Intelligence-Enabled Medical Devices](../sources/AI%20security%20and%20control/2026-10-19/FDA%20AI-enabled%20device%20list%20-%20denominator%20and%20public-evidence%20limitations.md) · tier 3 · webpage · 2026
- [More than algorithms: an analysis of safety events involving ML-enabled medical devices reported to the FDA](../sources/AI%20security%20and%20control/2026-10-19/More%20than%20algorithms%20-%20ML%20medical%20device%20safety%20events%20-%20Lyell%202023.md) · tier 2 · paper · 2023
