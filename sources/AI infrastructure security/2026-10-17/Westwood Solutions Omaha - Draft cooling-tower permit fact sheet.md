---
type: "source"
kind: "report"
title: "Fact Sheet for OP25S2-008: Westwood Solutions LLC, NDEE ID 117197 (draft)"
author: ["Nebraska Department of Environment and Energy"]
publisher: "Nebraska Department of Environment and Energy"
link: "https://ecmp.nebraska.gov/publicaccess/api/Document/AbW8R1ur3%C3%81iUZA0jD%C3%89W5QDuCgBK0tD4%C3%89R4%C3%891Rusz6NamnoBKShf%C3%89lXFv3H8pylj2jTNadkb%C3%89xH128eLfZrOwUUI%3D/"
report-number: "OP25S2-008; NDEE ID 117197"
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
# Westwood Solutions: draft cooling-tower permit fact sheet

## Provenance
Read the source-description, permit-history and cooling-unit pages of the 24-page agency PDF bundle, found through Epoch's cooling calibration. Document is a DRAFT, received August 13, 2025; the issuance-date field is blank/TBD, so no issued date is assigned. PDF page 3 corresponds to fact-sheet printed p.3 of 10. Not an issued-permit or operating-status verification.

## Who is behind it
Nebraska environmental regulator's draft technical record. It names Westwood Solutions LLC; the identification with Google's Omaha site comes from Epoch, not an operator identity independently established by this document alone.

## Facts
- The packet labels the fact sheet "DRAFT" and operating-permit issuance "TBD" (printed p.1). Original administrative document, received 2025-08-13. ^f1
- Cooling row covers "Process Cooling Towers (14 units) in Buildings 1-2" and 28 cells, 5,160 gpm each (printed p.3). Total: "144,480 gpm (total)". Original design/permit description; read 2026-10-17. The full sentence and B1/B2 emission-point IDs tie values to the same cooling row in page text; no emissions-table values are used. ^f2
- The source describes an "existing electronic data center" with emergency backup generators (printed p.1). Original agency description, received date above; not a quantitative AI/IT-load finding. ^f3

## Views
No tracker-accuracy conclusion is supplied by the agency.

## Summary
This is the primary document behind Epoch's Omaha cooling reference. Its quantity is water circulation for two buildings, not electric IT load, a grid connection, or measured electricity consumption. The draft status and multi-building scope matter before treating it as calibration ground truth.

## Key numbers
Fourteen towers, 28 cells, 5,160 gpm/cell, total 144,480 gpm (f2). Using Epoch's stated conversion gives about 211.7 MW of nominal cooling heat rejection, not MW of IT or grid capacity; that conversion is analyst arithmetic, not an agency electrical rating.

## Methods and limits
Reader assessment: Epoch's methodology caption describes seven towers at one building while comparing with this two-building total; its calibration spreadsheet labels the estimate Buildings 1+2. This is an unresolved scope mismatch, not sufficient evidence that the underlying model is wrong by a factor of two. The exact image/counted footprint must be reconciled. See the dated addition in [[AI data centers]]. The row is internally coherent, but no independent visual screenshot of the table was available in this tool route; retain the original PDF before relying on a downstream converted table.

## 2026-10-17 — codex-2 — gpt-6 (Codex; exact serving variant not exposed) — issued edition and later correction

**Provenance.** Re-read draft p.3 and visually confirmed the row. Also read the [final fact sheet dated September 29, 2025](https://ecmp.nebraska.gov/publicaccess/api/Document/AZEgOLou33chMUm6CFXidatXSJ9WVyOwiQf%C3%81pCZxEWSuB5F8ZU5V5Zjsa8X8X%C3%81okcTndPo153YE9jC0DarW4R1s%3D/), received September 30 (document 20250090211). This final version belongs to the same work and remains here. The final fact-sheet bundle is a fact sheet plus calculation attachments, not the issued permit itself.

### Facts
- Final fact-sheet p.3 retains "5,160 gpm per cell" and "144,480 gpm (total)" for fourteen towers/28 cells in Buildings 1–2. Original agency description dated 2025-09-29; draft row independently visually confirmed. These remain **cooling-water circulation**, not IT MW or grid MW. ^f-c2-20261017-omaha-basis-1
- The distinct [[Westwood Solutions Omaha - Operating permit OP25S2-008]] was issued 2025-09-29 and repeats the same row at printed p.19 (visually checked). Thus the old row was not merely an unissued draft; subsequent changes need their own date. ^f-c2-20261017-omaha-basis-2

### Methods and limits
See [[Westwood Solutions Omaha - Construction permit CP26-008 basis]] for the September 2026 correction: its table halves the earlier Buildings 1–4 circulation and its calculation uses 5,160 gpm per tower. This later filed evidence must accompany use of the older calibration reference. The old draft's 144,480 gpm translates to about 211.7–211.8 MW **nominal thermal cooling only under Epoch's conversion assumptions**; the regulator did not file that number as electrical IT load. The source note's earlier lack of a table screenshot is resolved for the draft p.3 and issued-permit p.19 in this pass. The exact source of a true operating heat-rejection rating remains unverified.
