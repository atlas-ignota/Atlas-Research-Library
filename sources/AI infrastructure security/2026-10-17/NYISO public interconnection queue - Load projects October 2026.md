---
type: "source"
kind: "dataset"
title: "NYISO Interconnection Queue: Load Projects and Load Project Tracking worksheets (17 October 2026 snapshot)"
author: ["New York Independent System Operator"]
publisher: "NYISO"
link: "https://www.nyiso.com/documents/20142/1407078/NYISO-Interconnection-Queue.xlsx"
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

# NYISO Interconnection Queue: Load Projects and Load Project Tracking worksheets (17 October 2026 snapshot)

## Provenance
Official XLSX downloaded by helper; parent parsed XLSX shared strings and worksheet XML to verify header cells, end-use/status codebooks, and the DAT-AI summary row. Raw dated download stays in the helper cache; selected-cell working transcript is in the run folder. No publication date inferred from the access date or old request dates.

## Who is behind it
NYISO's public project queue. Project identity, planned load and declared end-use are administrative records; they are not independently verified computation or energized capacity.

## Facts
- Public Load Projects header includes developer/project names, submission date, "Peak MW load" (E1), declared use, county/state/zone, "Points of Interconnection" (L1), utility/affected owner, "Project Status #" (O1), study bundle, update/study/agreement/backfeed fields (A1:U1). Original worksheet schema, retrieved 2026-10-17. As of the identified edition (read 2026-10-17). ^f1
- The status key explicitly distinguishes "11=IA Completed" and "14=In Service Commercial", alongside withdrawn, studies, construction, test and partial service (B90:B91). Original codebook, same snapshot. As of the identified edition (read 2026-10-17). ^f2
- Load Project Tracking B44:C44 pairs DAT-AI with "AI Datacenter"; O42 identifies NYCA and O44 contains **5,266 MW**, or **5,266,000 kW**, for that declared end-use row. XML cell coordinates confirm the alignment. This is requested electrical-load accounting, not installed IT load or observed AI use. Original snapshot and calculation. As of the identified edition (read 2026-10-17). ^f3
- End-use key B77:B87 separates general data centres, AI, cryptocurrency mining, manufacturing, research and hydrogen. The literal general category is "DAT Data Center" (B78). Names and connection geography are public; building street coordinates are not header fields. Original schema observation. As of the identified edition (read 2026-10-17). ^f4

## Views
- No independent accuracy/detection claim. A named request with declared AI use is a lead for corroboration, not proof of the actual tenant/workload. ^v1

## Summary
Unlike an aggregate-only large-load report, this workbook exposes project/developer identities and electrical connection geography. Its status and declared-use codebooks help distinguish AI-labelled requests from general centres and proposed from operating stages. Those fields are useful for matching planning records across sources, but the schema does not establish a complete census of all New York facilities. The companion technical bulletin specifies NYISO's load-interconnection thresholds, while smaller projects can follow transmission-owner procedures. Requested MW and the AI summary row should not be treated as measured operation. Workbook summary populations and exclusions vary; no overall all-project total is inferred here. Historical request dates establish the age of requests, not the first public reporting year.

## Key numbers
- DAT-AI NYCA row: 5,266 MW requested load (Load Project Tracking B44:C44/O44).
- Companion procedure: >10,000 kW at ≥115 kV or ≥80,000 kW below 115 kV; see [[NYISO Load Interconnection SIS Procedure - Technical Bulletin 266]].

## Methods and limits
Explicit worksheet-cell extraction verifies row/column alignment. Headers/codebooks/selected summary cells checked, not all project rows or study contents. First public publication year remains unestablished. No personal contact data reproduced.
