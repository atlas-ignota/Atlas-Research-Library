---
type: "source"
kind: "report"
title: "Inselnetzbetrieb der Gemeinde Bordesholm mit einer Großbatterie"
author: ["Waffenschmidt, Eberhard","Rummeny, Silvan","Günther, Frank","Klenner, Felix","Stankat, Paul Robert"]
issued: "2020-01-30"
publisher: "Tagung Zukünftige Stromnetze / Technische Hochschule Köln"
link: "https://www.waffenschmidt-aachen.de/publikationen/2020-01-Waffenschmidt-Zukunftsnetze/Waffenschmidt-Bordesholm-Zukunftsnetze2020-Presentation-final.pdf"
accessed: "2026-10-17"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Planned islanding and microgrid resilience"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Inselnetzbetrieb der Gemeinde Bordesholm mit einer Großbatterie

## Provenance
Read 27-slide author-hosted presentation; rendered slide 26 to verify the timing annotation and low-current trace. German quotes retained; paraphrases are translations.

## Who is behind it
TH Köln researchers, municipal utility, RES and SMA project participants; own-project presentation.

## Facts
Original field-test account, presented January 2020:
- Battery: up to "15 MWh / 12.5 MW"; town peak demand approximately 4 MW (slides4–5). ^f1
- Preliminary test divides the battery into grid-forming source and "Virtuelle Last"; source portion up to 7.5 MW (slide8). ^f2
- Preliminary black-start waveform states "Schwarzstart innerhalb 10,5 s möglich" (slide26). The rendered current is near zero: not town load restored within 10.5 seconds. ^f3
- Separate town island operation lasted "ca. 1h" with interruption and PV/CHP/biogas; battery balanced supply (slide13). ^f4
- PSCAD simulation is separately labelled "Simulation" (slide23), distinct from field measurements. ^f5

## Views
Authors expect grid control without large power stations to become feasible (slide19); qualitative conclusion. ^v1

## Summary
A short preliminary energisation clock and a later town-islanding interval describe different tests.

## Key numbers
10.5 seconds: preliminary voltage energisation; approximately one hour: island operation, not restoration duration.

## Methods and limits
No measured blackout-to-town-restoration clock or remote-access/firmware security test. The town trial included biogas; do not label it entirely gas-free.
