---
type: "source"
accessed: "2026-10-19"
areas: ["AI security and control"]
topics: ["Machinery stopping and functional safety standards"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "Funktionale Sicherheit von Maschinensteuerungen – Anwendung der DIN EN ISO 13849 –"
author: ["Hauke, Michael","Bömer, Thomas","Werner, Christian","Zimmermann, Jan","Dorra, Michael","Rempel, Paul","Bohlscheid, Albert","Borowski, Torsten","Lohmaier, Oliver","Lunfiel, Andy","Stein, Jonas","Uppenkamp, Jürgen","Köhler, Burkhard","Büllesbach, Karl-Heinz","Otto, Stefan","Ulrich, Martin","Steimers, Andre","Beckers, Marcel","Fechtner, Martin"]
issued: 2025
publisher: "Deutsche Gesetzliche Unfallversicherung (DGUV)"
link: "https://publikationen.dguv.de/widgets/pdf/download/article/5091"
report-number: "IFA Report 1/2025; earlier English IFA Report 2/2017e (July 2019)"
tier: 2
---

# Functional safety of machine controls — IFA 2025 and 2019 editions

**Provenance.** October 2025 German report: pp.18–19, 46, 51, 56–60 and 110–114 read; PL table/Figure 3.2 visually checked. Earlier English [2/2017e, July 2019](https://www.dguv.de/medien/ifa/en/pub/rep/pdf/reports-2019/report0217e/rep0217e.pdf), pp.118–119 read. Same work/edition lineage, retained in one note. Author spelling follows the 2025 imprint, including Andy Lunfiel.

**Who is behind it.** IFA, the German Social Accident Insurance's occupational-safety institute; detailed engineering guidance, not the standard or an installed-system audit. 2025 edition covers ISO 13849-1:2023; English predecessor covers 2015.

## Facts

- Emergency stopping should attain "mindestens PL c" (§6.5, p.51). As of 2025; repeats ISO 13850, not an application-specific maximum. ^f1
- "Performance Level" maps to hourly dangerous-failure frequency PFH: a [10^-5,10^-4), b [3×10^-6,10^-5), c [10^-6,3×10^-6), d [10^-7,10^-6), e [10^-8,10^-7), all h^-1 (Table 7.1, p.56; rows/columns visually verified). As of 2025; repeats ISO 13849-1; bands are criteria, not observed fleet rates. ^f2
- Verification/validation uses "Analysen und Tests" with planned responsibilities, conditions, acceptance criteria and recorded results (pp.110–114). As of 2025; institute's implementation guidance. ^f3
- Earlier worked emergency-stop circuit computes 1.1×10^-6 per hour and "PL c" using component data and assumed cycling (2019, pp.118–119). As of 2019; original illustrative calculation, not measured emergency demands. ^f4

## Views

- IFA warns that numerical PL/SIL/ASIL correspondence alone cannot establish equivalence; validation scope and individual requirements must be compared (p.113). ^v1

## Summary

The report joins required PL, design evidence and validation. Its quantitative model includes architecture, component reliability, diagnostics and common causes; software/systematic-failure requirements remain additional constraints. It distinguishes low-demand PFD from high/continuous-demand PFH and limits machinery SIL to 1–3 (pp.18–19). The 2019 example demonstrates that architecture Category 1 can implement stop Category 0 (p.118); these numbering schemes describe different properties.

## Key numbers

- PFH bands in ^f2; illustrative circuit estimate in ^f4, with assumed 742 switching cycles/year and channel MTTFD capped at 100 years (2019, p.119).

## Methods and limits

Guidance and modeled examples; no measured whole-stop failure rate. Selected sections read. Full text unavailable: 2025 imprint says "Diese Publikation ist urheberrechtlich geschützt. Die Vervielfältigung, auch auszugsweise, ist nur mit ausdrücklicher Genehmigung gestattet." (PDF p.2).
