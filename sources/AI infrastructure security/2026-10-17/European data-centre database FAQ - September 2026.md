---
type: "source"
kind: "report"
title: "Frequently asked questions on the European database on data centres, Version 1.9, September 2026"
author: ["European Commission"]
issued: "2026-09"
publisher: "European Commission"
link: "https://energy.ec.europa.eu/document/download/2597a32b-c791-4d87-a9da-57b64a3c4d7d_en?filename=2026_07_03+FAQ+on+European+database+on+data+centres+1v7-AA%281%29.pdf"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Data-centre registers, discovery and coverage"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Frequently asked questions on the European database on data centres, Version 1.9, September 2026

## Provenance
Official FAQ linked from the Commission portal. The PDF cover says version 1.9, September 2026 despite a URL retaining an older filename. Read scope slides 6–8, access/workflow slides 17–25 and ReferenceID/annual-recreation slides 29–37. Locations here use 1-based PDF slide/page numbers.

## Who is behind it
Commission operational guidance for its database; it explains implementation rather than supplying an independent security or coverage audit.

## Facts
- Slide 6 restates **≥500 kW installed IT** annual reporting. Slide 7 permits grouping computer rooms within a perimeter, but "different locations (physical perimeters) must be treated as different data centres". Original current guidance, September 2026. As of the identified edition (read 2026-10-17). ^f1
- Slide 8 excludes office/support equipment and scattered infrastructure such as "single servers, single racks". This is a coverage boundary, not a demonstration that fragmented AI computation escapes every other obligation. Original guidance. As of the identified edition (read 2026-10-17). ^f2
- "The ReferenceID is the unique identifier for each data centre in the database." It preserves the physical centre's continuity even if name/operator details change (slide 29). Slide 37 tells a new owner to use the same ID after transfer. Original implementation guidance. As of the identified edition (read 2026-10-17). ^f3
- Slide 36 says "The database does not carry over information from one reporting period to the next"; reporting entities recreate their centres each year. This is a manual-workflow limitation, not a statement that identifiers change annually. Original guidance. As of the identified edition (read 2026-10-17). ^f4

## Views
- No discovery/verification claim is measured. Registry continuity and operator authentication are design features; completeness depends on reporting and national coordination. ^v1

## Summary
The FAQ clarifies what counts as a reporting unit and how records persist. Multiple computer rooms can be grouped, but different physical perimeters require separate centres. Scattered servers and office equipment are excluded from the data-centre reporting scope described here. An assigned ReferenceID carries continuity through renaming or ownership changes, while the annual platform workflow still requires recreating data-centre entries. These details matter when matching records across years or asking whether a missing row means decommissioning, ownership transfer, a reporting error or an unreported site. The document does not estimate any of those rates. Authority and operator roles are access-controlled; this is not a publicly searchable collection of the underlying records.

## Key numbers
- 500 kW installed IT reporting screen; September 2026 version 1.9.

## Methods and limits
Selected operational sections read; no access account created and no confidential records accessed. The source's 80 slides are not all claimed as close-read.
