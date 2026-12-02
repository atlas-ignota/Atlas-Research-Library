---
type: source
kind: report
title: "RNNP 2025 Hovedrapport: Utviklingstrekk norsk sokkel — Risikonivå i norsk petroleumsvirksomhet"
author: ["Havindustritilsynet"]
issued: 2026
publisher: "Havtil / Norwegian Ocean Industry Authority"
link: "https://www.havtil.no/globalassets/rnnp/2025/rnnp-2025-hovedrapport-rev.pdf"
accessed: 2026-10-16
license: "Havtil material reusable with attribution; third-party images excluded"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial safety-system compromise, bypasses and independence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# RNNP 2025 Hovedrapport: Utviklingstrekk norsk sokkel — Risikonivå i norsk petroleumsvirksomhet

**Provenance.** Official revised annual Norwegian offshore risk report. Read scope and chapter7 barrier definitions/tables/commentary; visually checked Tables 7-2,7-3,7-4. Landing page dated March 24, 2026; foreword March 25. The measured period is 2025.

**Who is behind it.** Havtil, the Norwegian Ocean Industry Authority, publishes operator-reported safety data with industry participation. Reporting/test definitions and variation among installations matter; this is no adversarial resilience experiment.

## Facts

- Reports 2025 barrier-test data from ten operators (p. 143); the metric is "andel feil" (p. 138, fraction of failures). Original annual regulatory compilation of operator test records. ^f1
- Tables 7-2/7-3 give "Antall tester" and "Antall feil" (pp. 140–141, tests/failures). Visually checked 2025 values and separate installation counts are reproduced below; percentages are this note's calculations, not additional reported rates. ^f2
- Defines both pooled fault/test fraction and an equally weighted mean of installation fractions (p. 138: "total andel feil"). Original methods; these are different estimands. ^f3

## Views

- Havtil treats these observations as indicators of barrier performance and emphasizes installation-level variation; they do not measure an entire facility's accident probability. ^v1

## Key numbers

| Component | Failures / tests in 2025 | Calculated pooled fraction | Installations testing |
|---|---:|---:|---:|
| Fire detection |42 /33,004|0.127%|73|
| Gas detection |51 /17,386|0.293%|73|
| Riser emergency shutdown valve |10 /1,316|0.760%|70|
| Wing/master valves |130 /18,101|0.718%|84|
| Downhole safety valves |205 /7,316|2.802%|85|
| Blowdown valves |36 /3,279|1.098%|65|
| Pressure safety valves |111 /5,028|2.208%|71|
| BOP isolation |16 /2,915|0.549%|20|
| Deluge valves |22 /1,940|1.134%|73|
| Fire-pump start |21 /5,069|0.414%|61|

Failure/test counts: Tables 7-2/7-3 pp. 140–141; installations: Table 7-4 p. 148. All rows refer to the Norwegian continental shelf reporting population; installation categories need not share identical site coverage. Do not sum denominators into independent safety demands.

## Summary

The public report provides rare component-level empirical denominators for installed protection equipment. It separates tests performed from faults found and supplies the number of installations contributing tests. This lets a later reader assess differences between detector, valve and pump-start observations rather than assigning one generic reliability to all interlocks.

These are failures found through testing, not observed SIF failures during hazardous demands. Repeated tests on the same components are not independent plant accidents, and the record does not establish what happens when an attacker controls shared logic, sensors or actuation paths. Nor can a mean installation fraction be substituted for pooled failures divided by pooled tests: different weighting changes the result. All retained rows were checked visually because extracted column layout can merge neighboring values.

## Methods and limits

Operator reporting and test-performance indicators; component scope, diagnostic coverage, test procedures and reporting variation constrain transfer. No measured whole-SIF dangerous-demand PFD or attacker-conditioned probability found here. Do not multiply component fractions to infer independence or facility safety.
