---
type: "source"
kind: "report"
title: "Guide to the data points in the data centre register (DCReg): Information for operators of data centres in accordance with §§ 13, 14 Energieeffizienzgesetz, Version 1.1"
author: ["Bundesamt für Wirtschaft und Ausfuhrkontrolle"]
issued: "2024-06-11"
publisher: "Bundesamt für Wirtschaft und Ausfuhrkontrolle"
link: "https://www.bundeswirtschaftsministerium.de/RZReg/Downloads/guide-data-points-in-data-centre-register.pdf?__blob=publicationFile&v=1"
accessed: "2026-10-17"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Data-centre registers, discovery and coverage"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Guide to the data points in the data centre register (DCReg): Information for operators of data centres in accordance with §§ 13, 14 Energieeffizienzgesetz, Version 1.1

## Provenance
Official English implementation guide, found from the ministry's RZReg pages. Read scope, deadlines and field definitions (§§1–4), especially §2.9's electrical boundary. Full text: Guide to Germany data-centre register data points - Full text.

## Who is behind it
BAFA administrative guidance supporting the federal register. It states that the German text controls legal differences and later versions supersede earlier versions (p.2). The identified June 2024 edition is used here.

## Facts
- National reporting covers at least **300 kW non-redundant rated electrical load**; additional EU fields apply at **500 kW rated IT load** (p.6). The guide says the former "includes the rated load of the information technology and all equipment necessary for the proper operation of the data centre" (§2.9, p.8). Original administrative interpretation as of 2024-06-11. ^f1
- §2.9 permits using the maximum contracted upstream grid load; if the contract is absent or includes other premises, use non-redundant circuit-breaker capacities (p.8). The exact contracted-load shorthand is "ordered load". This is total facility capacity, not measured annual consumption. Original guidance. As of the identified edition (read 2026-10-17). ^f2
- First ≥500 kW total-load submissions are due "August 15, 2024"; first 300–<500 kW submissions "July 1, 2025" (p.7). The guide explicitly describes a three-month suspension of the prior May deadline and corresponding fines. Reporting concerns the prior calendar year (pp.5–7). Original implementation timetable. As of the identified edition (read 2026-10-17). ^f3
- Location at the national level is the facility's ZIP code; "A special ZIP code for bulk recipients is not accepted!" (§2.5,p.8). EU additions require owner/operator postal contact addresses and municipality-derived LAU code (§§4.1–4.3,p.14). Contacts must not be mistaken for the facility's physical street address. Original field definitions. As of the identified edition (read 2026-10-17). ^f4
- Annex 3 national fields include name/owner/operator, IT size class, floor area, separate IT and total loads, electricity/renewables, heat, traffic and efficiency; EU additions include type, start date, redundancy, computer-room area, grid/battery functions and server/storage ICT indicators (contents,pp.3–4; §§2–4). The guide's threshold warning is "at least 300 kW!" for the national data (§2,p.7). Original schema. As of the identified edition (read 2026-10-17). ^f5

## Views
- The authority describes the register as the first overview of German data-centre energy efficiency (p.6). It does not demonstrate completeness or AI-workload identification. ^v1

## Summary
The guide resolves a common denominator error: German national reporting is screened on total non-redundant facility electrical load, whereas the EU additions use IT load. It explains how contracted capacity or breaker capacity supplies the German screen, and separately reports IT capacity. It also explains two geographical fields: the national postcode and the EU LAU municipality code, alongside owner/operator contact addresses. The June 2024 timetable postpones the ≥500 kW total-load group's first deadline to August and starts the smaller band in July 2025. National information must be published and transmitted; the guide is not evidence that every reported field is centrally searchable or that all facilities complied. Its known edition is useful for historical implementation and should be paired with the statute and later public-platform description.

## Key numbers
- 300 kW total non-redundant load; 500 kW IT for additional EU information (p.6).
- First 15 August 2024 and 1 July 2025 deadlines (p.7).

## Methods and limits
Read the original 17-page guide's relevant definitions and timetable. No numerical table was used. The publication warns it may be revised; 2026 operational coverage is not inferred from this 2024 manual.
