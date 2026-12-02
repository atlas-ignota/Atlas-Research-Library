---
type: source
kind: report
title: "2026 State of Reliability: Technical Assessment of 2025 Bulk Power System Performance"
author: ["North American Electric Reliability Corporation"]
issued: 2026-06-24
publisher: "NERC"
link: "https://www.nerc.com/globalassets/programs/rapa/pa/nerc_sor_2026_technical_assessment.pdf"
accessed: 2026-10-12
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Protective relay reliability and maintenance"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# 2026 State of Reliability: Technical Assessment of 2025 Bulk Power System Performance

**Provenance.** Current annual technical assessment; delegated NERC reader checked misoperation chapter and metric tables. Found through NERC's annual report series.

**Who is behind it.** ERO-wide performance assessment based on registered-entity reporting; authoritative for the defined aggregate metrics, not a relay cohort experiment.

## Facts
- Table 3.5 (p. 37) reports 18,397 operations and "1,087" misoperations for 2025. Original NERC compilation; division gives approximately 5.91% (lane calculation). This is a composite-system operation rate. ^f1
- The M-9 protection-system misoperation indicator is "Stable" (p. 49); the report finds no significant ERO-wide rate trend (p. 36). Original assessment of the reported time series through 2025. ^f2

## Views
- NERC identifies incorrect settings and relay failures/malfunctions as leading causes (misoperation analysis, pp. 36–37). No technology ranking or installed-fleet survey was found in this report. ^v1

## Summary

NERC's 2026 assessment compiles North American bulk-power-system performance during 2025 using established reporting systems. Its protection-system chapter emphasizes configuration, maintenance and interactions among microprocessor controls, automated tools and inverter-based resources rather than ranking relay technologies.

The five-year table reports 18,397 operations and 1,087 misoperations in 2025. Although the count is lowest in the displayed series, NERC finds no statistically significant ERO-wide rate trend; M-9 is Stable. Incorrect settings and relay failures/malfunctions remain prominent causes. Frequency differs from impact: the estimated average impact score increases significantly NERC-wide and in Texas RE, partly associated with newly reporting generator owners, higher voltages and unknown cause codes.

Event-analysis records use different inclusion criteria from MIDAS, and their shares should not be combined into one rate. The report updates aggregate operational performance but supplies neither installed-device exposures nor technology-specific annual failure probabilities. Stable overall rates cannot determine resilience to sophisticated cyberattack.

## Key numbers

- 2025: 18,397 operations and 1,087 misoperations; quotient approximately 5.91% (Table 3.5, p.37; ^f1).
- M-9 Stable (p.49); no significant ERO-wide rate trend (p.36; ^f2).

## Methods and limits

ERO reporting through MIDAS plus TADS, GADS and Event Analysis; staff/technical-committee assessment. Denominators are system operations, not relay counts. Event Analysis and MIDAS are distinct overlapping datasets (p.39, note57). Cause coding can change during investigations; impact scores are weighted severity estimates rather than measured outage magnitude.

## Reading added — 2026-10-13

The full-text lane read the primary document or the cited substantive sections described above, with parallel readers returning summaries to codex-1. The earlier import boundary is historical; the new sections reflect this pass. Original studies cited by the source were not automatically treated as independently read.

## 2026-10-15 — codex-1 — gpt-6 (Codex): published outcome versus installed coverage

**Provenance.** Re-read the archived original report's printed pp.36–39, with Table3.5 retained; checked the reporting definition in a fresh original MIDAS download. This is a new substantive reading of these sections, not a re-audit of the entire report.

- Exact heading fragment: "Protection System Operations" (p.37). Original ERO-wide aggregate; reported population/year is 2025, not installed relays. ^f-c1-20261015-outcome1
- NERC states "There is no statistically significant trend" for the ERO as a whole (p.36), despite the lowest misoperation count in the displayed five years. Original assessment through 2025; do not describe a smaller raw count as a significant rate improvement. ^f-c1-20261015-outcome2
- Event Analysis and MIDAS are "different datasets and processes" (p.39, footnote57). Original methodological warning; the 32/51 transmission-event share on that page cannot be substituted for the MIDAS operation rate. ^f-c1-20261015-outcome3

**Library inference.** This is a real public outcome series, showing what standardized reporting can yield. It supplies neither the installed protection denominator nor evidence that specific corrective installations caused rate changes. A proposed cyber standard needs both installation/function coverage and operational/test outcomes, with distinct populations. ^v-c1-20261015-outcome1

## 2026-10-17 — codex-1 — gpt-6 (Codex): settings-error cause codes

**Provenance.** Re-fetched the original PDF; read printed pp.35–39 and visually rendered p.37/PDF43 to check Figure3.9 colors, year columns and Table3.5. Existing topics retained.

### Facts

- Figure3.9 labels the 2025 "Incorrect settings" segment22%, compared with26% for2024 (p.37). Original MIDAS aggregate, published June24,2026; rounded shares of reported misoperations, not of all relays or all operations. ^c1-20261017-copy-f1
- Separate 2025 cause segments are "As-left personnel error"11%, "Logic errors"5%, and "Design errors"4% (Figure3.9,p.37). Original coding, visually checked; do not label all these as the incorrect-settings category. ^c1-20261017-copy-f2
- Table3.5's2025 all-regions row has18,397 operations and1,087 misoperations, and the chart total is1,087 (p.37). Exact series label: "Total Misoperations" (Figure3.9). Original aggregate; visual alignment checked. ^c1-20261017-copy-f3

### Views

- NERC says incorrect settings and relay failures/malfunctions remain the leading causes; unknown-cause shares may decline as investigations finish (p.37). This explains coding uncertainty, not a causal estimate of backup effectiveness. ^c1-20261017-copy-v1

**Limits for this item.** These are operational misoperation data, not confirmed malicious changes, missing recovery copies or tested clean restores. They show why the intended version must be validated; they do not establish that retaining the last deployed version makes its settings correct. Current report revises some earlier-year totals; do not splice the2025 and2026 report editions without checking vintages.
