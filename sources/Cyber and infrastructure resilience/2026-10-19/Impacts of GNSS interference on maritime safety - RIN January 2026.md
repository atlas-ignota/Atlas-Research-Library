---
type: "source"
kind: "report"
title: "Impacts of GNSS Interference on Maritime Safety"
author: ["Faragher, Ramsey","Carrioni-Burnett, Ivana-Maria","Royal Institute of Navigation Maritime GNSS Interference Working Group"]
issued: "2026-01-23"
publisher: "Royal Institute of Navigation"
link: "https://rin.org.uk/page/RIN_Maritime_Report"
accessed: "2026-10-19"
license: "Free use for improvement of safety, training and industry awareness with appropriate attribution (p. 5)"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["GNSS interference and transport navigation resilience"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
reviewed-url: "https://digitalyacht.net/wp-content/uploads/2026/03/the_rin_maritime_report_v1.2.pdf"
---
# Impacts of GNSS Interference on Maritime Safety

## Provenance

RIN report downloaded from Digital Yacht’s public mirror after RIN’s landing page returned 403. Read front matter, executive summary, survey pp. 27–42, selected vessel-dependency sections and solutions/recommendations. UK DSIT’s PNT overview independently identifies the report and publication date. The mirror filename labels it v1.2, while the final page prints V1.250126; no revision date is inferred from that string.

## Who is behind it

Navigation professional body; over 130 working-group participants, including mariners, authorities, researchers, manufacturers and commercial intelligence firms. DSIT’s National PNT Office partly funded it (DSIT overview). Main authors are identified on p. 7. Equipment suppliers have commercial interests in resilience upgrades; the survey is open and self-selected.

## Facts

- The survey had "271 respondents" as of 10 January 2026 (p. 27); 212 reported experiencing interference (p. 29). Original self-report sample, dominated by tanker respondents and senior bridge roles; not a probability sample of global ships or voyages. ^f1

- Survey respondents report interference with radar on 51% of responses and satellite communications on 33% (p. 34): "51% of respondents" for radar. Original survey summary as of the report; a radar display/software dependency is not proof that RF radar sensing itself was jammed. ^f2

- For recovery, the authors state GNSS receivers needed manual adjustment or power cycling "20% of the time" and report no permanently damaged GNSS receivers (p. 37). Survey-derived description, not a fleet-wide failure/replacement rate; other equipment interventions are also reported. ^f3

- The report states "14% of respondents" experienced an unsafe or unlawful situation (p. 42). Original retrospective self-report, not independently investigated safety cases. ^f4

## Views

- RIN argues that GNSS corruption can pollute apparent backups and non-navigation systems; it recommends removing unnecessary GNSS dependencies, testing distress equipment, independent cross-checks and enforceable receiver performance standards (pp. 9–10, 47, 89–97). It treats these as urgent safety needs, without a quantified accident probability. ^v1

- RIN describes eLoran and R-Mode as complementary terrestrial approaches, while noting eLoran propagation/accuracy limits, R-Mode’s deployment and propagation limits, and low readiness of quantum inertial navigation (pp. 84–87). These are expert assessments and partly repeat project/provider sources, not new at-sea comparative trials. ^v2

## Summary

The report combines a mariner survey, technical dependencies and practical guidance. Its main contribution is to show why a ship’s GPS failure can propagate beyond navigation: AIS and chart systems, radar software, gyro/inertial updates, distress equipment and satellite terminals may consume the same false position or time. It describes how an apparent independent backup can remain corrupted or require manual recovery after leaving the interference area. The survey reports substantial radar and satcom problems, but these are respondents’ experiences rather than equipment fault isolation or a representative prevalence estimate.

The report raises particular concern about distress systems transmitting incorrect positions. It recommends manufacturer testing, navigation-equipment standards, removal of unnecessary connections, warning services and navigation skills independent of GNSS. The solutions section distinguishes hardening GNSS reception from obtaining a genuinely complementary navigation source.

Several cautions matter. The survey discussion mixes a 1 December data-compilation statement with a 10 January respondent total. Its suggested ±6% frequentist margin does not cure open-survey selection bias. Page 35 gives 35% for GMDSS impact in prose and 20% in the pull quote; this note does not choose one. The executive summary links interference to named groundings/collisions using news/vendor material; it does not establish those causes through official accident investigations. Those links should remain attributed claims.

## Key numbers

- 271 respondents; 212 report experience (pp. 27, 29).
- 51% report radar impact, 33% satcom impact (p. 34); 14% unsafe/unlawful situation (p. 42).
- GNSS manual adjustment/power cycle described as 20% of the time (p. 37).

## Methods and limits

Self-selection, recall, differing question response denominators and no independently verified equipment/incident records. Authors’ margin-of-error claim does not establish population representativeness. Internal GMDSS percentage inconsistency and date ambiguity are retained. Figures’ individual bar counts were not visually checked.
