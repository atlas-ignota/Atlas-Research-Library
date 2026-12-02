---
type: "source"
kind: "dataset"
title: "CyberSeek cybersecurity supply and demand data"
author: ["Lightcast","CompTIA","National Initiative for Cybersecurity Education"]
publisher: "CyberSeek"
link: "https://www.cyberseek.org/heatmap.html"
accessed: "2026-10-19"
tier: 2
areas: ["The field"]
topics: ["AI security talent and practitioner transitions"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# CyberSeek cybersecurity supply and demand data

**Provenance.** Read the [project homepage and methodology](https://www.cyberseek.org/), [June 2, 2025 release](https://www.cyberseek.org/docs/06-02-2025_CyberSeek_June_2025.pdf) and live heat-map assets on 2026-10-19. The associated [NIST announcement](https://www.nist.gov/news-events/news/2025/06/new-cyberseek-updates-reveal-57000-increase-cybersecurity-job-openings) confirms the release. Checked the national row in the CSV loaded by the site's own heatmap.js, rather than relying on static HTML placeholders. No publication date is assigned to this changing dataset.

**Who is behind it.** Joint project of Lightcast (commercial labour-market data), CompTIA (training/certification) and NICE at NIST (cyber workforce development). NIST identifies financial assistance award 60NANB22D100. The partners have workforce-development interests; Lightcast's classification and supply/demand models are not fully reproducible from the public aggregate outputs.

## Facts

- Employers issued 514,359 US job listings during May 2024–April 2025: “514,359 job listings over the past 12 months” (release, p. 1), with footnote “12-month period spanning May 2024 through April 2025”. As of June 2, 2025; original project analysis of listings for dedicated cyber jobs and adjacent technical jobs with heavy cyber requirements. This is a period flow of advertisements, not a stock of posts still vacant on one date. ^f1
- The release reports an increase of “nearly 57,000 listings, or 12%” over the previous 12-month reporting period (p. 1). As of June 2, 2025; original comparison of posting volumes, not hiring outcomes. ^f2
- The accompanying modelled supply/demand ratio is “74%” (release, p. 2). The homepage methodology includes employed people and relevant active jobseekers in supply, while demand includes employee separations as well as employment and openings: “not only by employment and job openings, but also an estimation of the number of employee separations.” As of the 2025 release/current methods read 2026-10-19; original model. The ratio is not the percentage of advertisements filled, or the share of jobseekers finding jobs. ^f3
- Cyber roles are identified using “skill and tool proficiencies, occupations, job titles, and certifications found in job postings” (homepage, Our Methodology). Supply inputs include “government employment data, historic cybersecurity job openings and social profile data”; NICE role assignments map tasks/KSAs to job titles, skills and certifications. As read 2026-10-19; original methods description. Certification-holder counts support a separate dashboard comparison and should not be equated with unemployed labour supply. ^f4
- The live [all_data.csv](https://www.cyberseek.org/data/heatmap/all_data.csv) national row has year “Current”, total_postings “514359”, employment_estimate “1337400”, and supply_demand_ratio “0.744123867”. The script labels Current as “2025”. As read 2026-10-19; original machine-readable output, checked against its column headers and June release. Employment is a separate estimated stock; do not divide it by annual posting volume to reconstruct the published ratio. ^f5
- The live site contains conflicting date labels: homepage insights say “May 2024-April 2025”, but its methods footer says “September 2023 through August 2024”; the heat-map static template still shows “457,398” for both openings and employment. As read 2026-10-19; original page text, not additional valid totals. Use the dated release for the reporting window in ^f1. ^f6

## Views

- NICE director Rodney Petersen interprets the postings as a reason to provide realistic entry-level opportunities and develop existing talent (release, p. 1). Lightcast's Matthew Walsh interprets its model as continuing workforce scarcity (p. 2). These are partner assessments; neither is an independent validation of the size of the gap. ^v1

## Summary

CyberSeek supplies evidence about employers' advertised demand and estimated workforce supply at national, state and metro levels. Its 514,359 headline is the number of advertisements over a specified year. It includes adjacent technical occupations with substantial security requirements, which makes its scope broader than a job-title-only search for cybersecurity analysts. Annual advertisements are not necessarily unique contemporaneous vacancies or additional headcount: they can cover replacement hiring as well as growth, and the release does not report how many remained unfilled.

The supply/demand percentage comes from a separate model using employment, advertising history, social-profile evidence and workforce movements. Its supply includes employed professionals as well as relevant jobseekers. Public methodological prose does not provide a complete replicable equation, classification thresholds or uncertainty bounds. The material read also does not specify all deduplication and reposting rules, so no claim that every advertisement equals one distinct funded position is warranted.

The live assets still correspond to the June 2025 release at access, despite inconsistent static labels. The release provides the clearest dated observation. The CSV confirms the posted total and distinguishes the employment estimate from the posting count; the two are different statistical units.

## Key numbers

- May 2024–April 2025: 514,359 US listings; reported growth nearly 57,000/12%; modelled supply/demand ratio 74% (^f1–^f3).
- Live Current row: estimated employed workforce 1,337,400, separate from listings (^f5).

## Methods and limits

- Posting classification plus separate employment/supply modelling; not a representative survey of open employer vacancies or an observed vacancy-fill rate.
- Current online labels disagree. No later dated release was located in the searches for 2026 updates; this is a search result, not proof that none exists.
