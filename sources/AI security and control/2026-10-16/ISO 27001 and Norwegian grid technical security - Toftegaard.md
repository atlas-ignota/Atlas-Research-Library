---
type: "source"
accessed: "2026-10-16"
areas: ["AI security and control"]
topics: ["AI assurance professions and certification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "An Effect Analysis of ISO/IEC 27001 Certification on Technical Security of Norwegian Grid Operators"
author: ["Arntzen Toftegaard, Øyvind Anders"]
issued: "2022-12-17"
publisher: "2022 IEEE International Conference on Big Data (Big Data)"
link: "https://doi.org/10.1109/BigData55660.2022.10020529"
doi: "10.1109/bigdata55660.2022.10020529"
tier: 2
---
# An Effect Analysis of ISO/IEC 27001 Certification on Technical Security of Norwegian Grid Operators

**Provenance.** Read the accepted manuscript linked from [NVA](https://nva.sikt.no/registration/0198cc64fe96-b94d823d-87c4-40dc-a92d-b813f3cb08b1), especially §§III–VII. DOI bibliography gives December 17, 2022; NVA lists publication year 2023. Author's full accented byline retained instead of the helper's split/unaccented name. Results below are prose estimates, not additional flattened-table cells.

**Who is behind it.** Author affiliated with NTNU and Norway's Energy Regulatory Authority. Uses commercial external ratings from BlackKite and SecurityScorecard; their opacity is a measurement limitation.

## Facts

- "scores from 400 entities were collected during March 2022" (§III.E, manuscript pp.4–5; original cross-section): 90 Norwegian and 105 German grid operators; 102 Norwegian and 103 German banks. BlackKite covers all 400, SecurityScorecard 341, including 54/90 Norwegian operators. ^f1
- The design "relied on differences between Norway and Germany" (§III.B; original design). German operators' certification is inferred from a legal requirement; Norway's from survey/regulator evidence; bank status is unknown. This is not an observed pre/post certification panel. ^f2
- Aggregate score-effect estimates are "0.707" and "-0.036" on 0–100 ratings (§V, manuscript p.8; original alternative aggregations), neither statistically significant. One small-operator subgroup is significant under one aggregation; other findings are inconclusive. This is neither a breach rate nor proof of no benefit. ^f3

## Views

- Toftegaard questions whether certification assures externally visible technical security and recommends more objective assessment, while recognizing the limits of external ratings and causal inference (§§VI–VII). ^v1

## Summary

The study attempts a comparison beyond companies' self-reported certification benefits. It subtracts the cross-country banking difference from the grid-operator difference to adjust for national background. The overall estimates are small and uncertain. This modified DiD logic still requires strong country-sector comparability assumptions and relies on inferred certification status. It cannot establish which auditor missed which control, whether internal protections improved, or whether an attested organization subsequently suffered a breach.

## Key numbers

March 2022, 400 entities; alternative aggregate estimates 0.707 and −0.036 rating points (§§III,V).

## Methods and limits

Cross-sectional country/sector comparison; assumed certification, opaque rating models, missing coverage, ceiling effects and invisible internal systems. No longitudinal breach outcome.

## Reproduction

No full text. NVA's attached IEEE notice requires permission for "redistribution to servers or lists". Short quotations total fewer than 25 words. Full legal notice retained in the run's metadata snapshot.
