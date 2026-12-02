---
type: source
kind: paper
title: "Completeness of spontaneously reported adverse drug reactions in 4 databases"
author: ["Dedefo, Mohammed Gebre", "Kassie, Gizat M.", "Gebreyohannes, Eyob Alemayehu", "Lim, Renly", "Roughead, Elizabeth", "Kalisch Ellett, Lisa"]
issued: 2025-07-28
publisher: "British Journal of Clinical Pharmacology"
link: "https://doi.org/10.1002/bcp.70182"
doi: "10.1002/bcp.70182"
accessed: 2026-10-15
license: "CC BY 4.0"
tier: 2
areas: ["AI security and control"]
topics: ["Incident report fields and coding reliability"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Completeness of spontaneously reported adverse drug reactions in 4 databases (Dedefo et al., 2025)

**Provenance.** A peer-reviewed open-access article, Br J Clin Pharmacol 91(12):3389–3400. A delegated reader retrieved it from PMC (PMC12648374) with `fetch-source`. This lane read the abstract and results §§3.2–3.4 in this session. Section numbers are the article's; the extracted text has no page numbers.

**Who is behind it.** Pharmacy and pharmacoepidemiology researchers at the University of South Australia's Quality Use of Medicines and Pharmacy Research Centre, with Flinders, SAHMRI and UWA affiliations. They are academic users of regulators' public data, with no apparent stake.

## Facts
- Data: "290 079 individual case safety reports" for three diabetes drug classes, 2014–2023, from Canada's database, FAERS, the UK Yellow Card Scheme and Denmark's database. Completeness is scored with the WHO-UMC vigiGrade variables (Abstract; §2). ^f1
- Field-level results: "Information on the primary reporter and outcomes were nearly 100% complete across all 4 databases" (except Canada's outcome at 59%), and "Sex was reported in >90% of reports". "Age was recorded in 3/4 of the reports" in three databases and "(51%) of reports in the FAERS database". The least complete were route of administration "at 44% of reports" in the UK and "the event date, with 50% … completeness in FAERS" (§3.2). ^f2
- Whole-report completeness: "all variables were complete in 30% of the reports in both the Canadian and FAERS databases, 40% of reports in the UK database and 51% of reports in the Denmark database" (§3.3). ^f3
- Seriousness raises completeness in FAERS: "completeness was higher for serious reports compared to nonserious reports for the variables age (68 vs . 38% …), indication (69 vs . 55% …) and event date (61 vs . 42% …)" (§3.4). Canada showed the reverse for several variables (§3.4). ^f4
- Trend: in the UK there was "a substantial decrease in the completeness of reports … for 2 variables, age and route of administration, between 2020 to 2023" (§3.3). ^f5

## Views
- The authors conclude that "Enhancing awareness about providing complete information during ADR reporting is essential for collecting complete data and allowing signal detection" (Abstract). The recommendation is general and not tested. ^v1

## Summary
Across four national pharmacovigilance databases, identity and administrative fields (reporter, sex, outcome) are almost always present. The timing field needed to judge causation (event date, and therefore time to onset) is the one most often missing: only half of FAERS reports have it. Only 30–51% of reports have every vigiGrade variable. Serious reports are more complete in FAERS, which suggests reporters invest more when stakes are higher, but Canada shows the reverse. Completeness also fell over time for some UK fields.

For AI incident formats, the analogue is that the date and time fields investigators most need to order events are the ones reporters leave blank. Seriousness-linked effort is not a dependable fix. This is Library inference.

## Key numbers
- 290,079 reports; 4 databases; 2014–2023 (^f1).
- FAERS: age 51%, event date 50% (^f2).
- All variables complete: 30% (Canada, FAERS), 40% (UK), 51% (Denmark) (^f3).
- FAERS serious vs non-serious: age 68 vs 38%, event date 61 vs 42% (^f4).

## Methods and limits
- One therapeutic area, and public extracts only. Fields not released publicly cannot be assessed (indication is absent in the UK and Danish public data). vigiGrade's variable list sets what counts as "complete".
