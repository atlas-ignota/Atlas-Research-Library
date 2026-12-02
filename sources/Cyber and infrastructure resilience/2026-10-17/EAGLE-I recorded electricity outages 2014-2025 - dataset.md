---
type: "source"
kind: "dataset"
title: "The Environment for Analysis of Geo-Located Energy Information’s Recorded Electricity Outages 2014-2025"
author: ["Brelsford, Christa","Tennille, Sarah","Myers, Aaron","Chinthavali, Supriya","Tansakul, Varisara","Denman, Matthew","Coletti, Mark","Grant, Joshua","Lee, Sangkeun","Allen, Karl","Johnson, Evelyn","Huihui, Jonathan","Hamaker, Alec","Newby, Scott","Medlen, Kyle","Maguire, Dakotah","Dunivan Stahl, Chelsey","Moehl, Jessica","Redmond, Daniel P.","Redmon, Daniel","Sanyal, Jibonananda","Bhaduri, Budhendra"]
issued: "2026"
publisher: "figshare"
link: "https://figshare.com/articles/dataset/The_Environment_for_Analysis_of_Geo-Located_Energy_Information_s_Recorded_Electricity_Outages_2014-2022/24237376/4"
doi: "10.6084/M9.FIGSHARE.24237376.V4"
accessed: "2026-10-17"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Electricity outage duration and restoration measurement"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# The Environment for Analysis of Geo-Located Energy Information’s Recorded Electricity Outages 2014-2025

**Provenance.** Read the [Figshare API record](https://api.figshare.com/v2/articles/24237376), including description, license, version, timestamps and complete file manifest. Verified the version-specific DOI with bib. This note covers the dataset; its methodological companion is [[EAGLE-I county outage data descriptor 2014-2022]]. Bulk CSV contents were not downloaded or reanalyzed.

**Who is behind it.** EAGLE-I's ORNL data creators; DOE CESER funding is stated in the repository. The API credits both Daniel P. Redmond and Daniel Redmon; the verified dataset attribution is retained without guessing whether those entries represent one person.

## Facts

- Version 4 includes a 2025 file: "eaglei_outages_2025.csv" (API files manifest), in addition to annual files beginning in 2014. The description states "UPDATE 2/24/2026: Added 2025 outage data." Original repository record, checked 2026-10-17. ^f1
- API publication timestamp is "2026-02-25T18:52:23Z" (published_date), while bib supplies issued 2026 and the API's generated citation still says 2023. These refer to the current version versus the original dataset's history, not to the start of outage observations. Original metadata inspected 2026-10-17. ^f2
- Supplementary quality/coverage files still cover "2018-2022", and the modeled county-customer population remains "as of 2022" (description). Original current repository metadata, checked 2026-10-17; no newer quality or denominator files were established. ^f3

## Views

- No separate recommendation extracted. The record's unchanged description of an eight-year series is stale relative to its 2014–2025 title and manifest; that is an observation about metadata consistency. ^v1

## Summary

The publicly downloadable record has expanded beyond the 2014–2022 range in the 2024 Scientific Data paper. Its version-specific DOI provides a reproducible citation for the 2014–2025 release. Outage CSVs, accompanying scripts, modeled customer populations and data-quality files are separately identified in the manifest. An analyst should preserve this version when reproducing a duration estimate, rather than assume that an unversioned landing page always represents the same years.

The additional observations do not establish that coverage, missing-data treatment or denominators improved equivalently. The repository still describes 2018–2022 coverage and quality supplements and a 2022 customer denominator. This session verified availability and metadata, not the integrity or content of the multigigabyte observations. The underlying county series needs reconstruction assumptions to produce individual customer durations, as explained by the descriptor and the NREL/PNNL study.

## Key numbers

- Current repository version: 4, published February 25, 2026 (f1–f2).
- Annual outage files: 2014–2025; supplementary coverage/DQI: 2018–2022 (f1,f3).

## Methods and limits

Repository/API and DOI inspection only. No new empirical distribution was calculated. The API description has stale wording and a historical citation year. Later versions belong in this same note; the journal descriptor is a separate documentation work.
