---
type: "source"
kind: "paper"
title: "Benefit-Risk Reporting for FDA-Cleared Artificial Intelligence−Enabled Medical Devices"
author: ["Lin, John C.","Jain, Bhav","Iyer, Jay M.","Rola, Ishan","Srinivasan, Anusha R.","Kang, Chaerim","Patel, Heta","Parikh, Ravi B."]
issued: "2025-09-26"
publisher: "JAMA Health Forum"
link: "http://dx.doi.org/10.1001/jamahealthforum.2025.3351"
doi: "10.1001/jamahealthforum.2025.3351"
license: "CC BY 4.0"
accessed: "2026-10-19"
tier: 1
areas: ["AI security and control"]
topics: ["Product recalls and safety-stop implementation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Benefit-Risk Reporting for FDA-Cleared Artificial Intelligence−Enabled Medical Devices

**Provenance.** Original cross-sectional study found through the question's JAMA Health Forum lead. Read Europe PMC's published JATS XML (PMC12475944), including main text, structured tables and disclosures. [Publisher](https://jamanetwork.com/journals/jama-health-forum/fullarticle/2839236); [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12475944/). DOI metadata verified. Important internal numerical discrepancies are recorded below.

**Who is behind it.** Academic clinical and health-policy researchers at US medical schools, led by Emory and Winship Cancer Institute researcher Parikh. Parikh reports extensive outside grants, consulting fees and equity involving health-data, AI and care-delivery companies; the article lists these in its disclosures. This is an independent public-record assessment, not FDA's own audit. Authors advocate more rigorous and transparent AI-device oversight.

## Facts
- **Population and follow-up:** “between September 29, 1995, and July 27, 2023” defines the clearance cohort; records were linked to MAUDE and recalls “on November 3, 2024” (Methods, Data Collection and Selection Criteria). There were 691 entries. The unit is individual clearance, because products may receive multiple clearances (Limitations). Original FDA-record linkage. ^f1
- **Recall entries versus devices:** “Forty devices (5.8%) were recalled 113 times in total” (Results, Device Recalls). However, Discussion later states “111 recalls of 39 devices”. The Results and Table 1 agree on 40, and the Abstract agrees on 113; the discrepancy is unresolved, not silently reconciled. As of November 3, 2024; original analysis. ^f2
- **Cause categories:** “Most recalls (85 [75.2%]) were due to software issues”; “26 [23.0%]” were attributed to physical- or patient-related harms (Results, Device Recalls). Denominator is 113 recall entries. Examples include startup delays, dosing and image-routing errors and acoustic noise; “software” is not equivalent to an AI-model cause. Original study classifications, November 2024. ^f3
- **Adverse reports:** “489 adverse events were reported to the FDA for 36 devices (5.2%)”; the breakdown is “458 malfunctions, 30 injuries, and 1 death” (Results, Reporting of Safety, Risks, and Adverse Events). These are MAUDE reports associated with the clearance cohort, not adjudicated AI-caused harms or a patient-exposure rate. Original linkage, November 2024. ^f4
- **Public evidence:** “323 device summaries (46.7%) did not report study design” (Results, Reporting of Study Design, Data Availability, and Efficacy); 49 reported prospective collection and four both retrospective and prospective. Lack of a reported study design is distinct from lack of clinical validation. Original abstraction, summaries collected July 2023–January 2024. ^f5

## Views
- Lin and colleagues recommend standardized premarket reporting, dedicated AI regulatory approaches, and proactive monitoring through end-user health systems. They argue that voluntary/report-based systems can miss diagnostic or prognostic errors as performance drifts; the recommendations were not evaluated as interventions (Discussion and Conclusions). ^v1

## Summary
The researchers connect the FDA's historical AI-device list, clearance decision summaries, published evidence, MAUDE reports and recall records. The cohort contains 691 clearances through July 2023, with postmarket matching in November 2024. Their main Results give 40 devices recalled 113 times and 36 devices associated with 489 adverse reports. Those measures use devices/clearances as denominators, not procedures, installed units or patients.

The authors classify most recall entries as software-related, but the examples cover many components of AI-containing products. Dosing, image routing, hardware start-up and acoustic hazards do not all implicate a learned algorithm. The study therefore complements, rather than replaces, narrative-level work identifying explicit AI involvement.

Most decision summaries omit several study-design, safety or demographic details. This supports an assessment of reporting transparency; it does not show that the regulator received none of that information. The authors explicitly acknowledge incomplete public disclosure and multiple clearances for a product. Unequal time on market also complicates their comparisons before and after 2021.

The paper contains an unresolved discrepancy between the Results' 113 recalls/40 devices and Discussion's 111/39. Other numbers also need care: its Key Points say 385 missing sample sizes while Results says 368. The often repeated 1.6% randomized-trial figure uses the 368 entries with a stated design as its denominator, rather than all 691. This note prioritizes directly relevant Results figures and flags inconsistencies.

## Key numbers
- 691 clearances through July 27, 2023, matched November 3, 2024 (Methods; f1).
- Results: 40/691 devices (5.8%), 113 recall entries; Discussion: 39 and 111 (f2).
- 85/113 software-related entries (75.2%); 489 reports for 36/691 devices (5.2%) (f3–f4).

## Methods and limits
- Manual codebook-based abstraction and device-identifier linkage; dataset provided as Supplement 3 but not independently reanalyzed here.
- Recall categories describe whole devices. MAUDE linkage does not establish event causation or reporting completeness. See [[About MAUDE - FDA database limitations]].
- Do not pool with Lee's 950-device or Windecker's 903-device cohorts: they overlap and use different cutoffs and definitions.
