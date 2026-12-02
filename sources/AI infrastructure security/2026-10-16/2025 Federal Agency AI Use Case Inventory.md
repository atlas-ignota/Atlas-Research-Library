---
type: source
kind: dataset
title: "2025 Federal Agency Artificial Intelligence Use Case Inventory"
author: ["Office of Management and Budget"]
publisher: "OMB Office of the Federal Chief Information Officer"
link: "https://github.com/ombegov/2025-Federal-Agency-AI-Use-Case-Inventory"
accessed: 2026-10-16
tier: 2
areas: ["AI infrastructure security"]
topics: ["Government AI procurement and audit"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# 2025 Federal Agency Artificial Intelligence Use Case Inventory

## Provenance

Official OMB repository, found through federal-inventory searches. Read README and selected data-dictionary fields; downloaded both complete CSVs on 2026-10-16. The README summary is explicitly as of 2026-04-13; no publication date was inferred from that date. Working snapshots are in logs/codex-1-research-20261016-government-model-deployment/.

## Who is behind it

OMB consolidates agency-published inventories and standardizes some answers. These remain agency self-reports, compiled at different times, with incomplete and differently granular disclosures; the repository is not an independent deployment audit.

## Facts

- The README reports "3,611 individually-reported AI use cases (all stages of development)" and "445 high-impact AI use cases" (Summary, as of 2026-04-13). Its table totals 1,818 under "Deployed and Piloted AI Use Cases". Original OMB compilation, not counts of frontier models, autonomous systems or unique organizations. ^f1

- Common COTS tasks have separate consolidated reporting, and "A use case that is high-impact is not eligible for reporting in the consolidated format" (Key Considerations). As of the 2025 reporting round; original reporting design. The COTS CSV has actual-product and estimated-license/user columns. ^f2

- Excluded categories include "Department of War use cases" and AI in national security systems or the Intelligence Community (Exclusion Criteria). As of this repository snapshot; repeats the governing scope in [[M-25-21 - Accelerating Federal Use of AI]]. ^f3

- The dictionary asks whether an independent review was done by someone "who has not been involved in the AI’s development" and whether a use has an appropriate fail-safe; both are "Required: Yes, only for high-impact deployed use cases" (data_dictionary.md, fields 31 and 34). As of 2025 reporting instructions; original field definitions. A Yes answer does not describe or test the mechanism. ^f4

- Snapshot check: importing the downloaded COTS CSV gives 900 rows and 45 distinct Agency strings, whereas the README says "46 agency submissions for consolidated COTS AI use cases" (local calculation, 2026-10-16). The individual CSV contains 3,611 rows; stage strings are 1,040 Deployed, 440 Pilot, 1,479 Pre-deployment, 314 Retired and 338 blank. These are reproducible snapshot observations, not a corrected official total; the README’s 1,818 combines more than the 1,480 explicitly labelled Deployed/Pilot rows. ^f5

## Views

- OMB describes consolidated reporting as reducing reporting burden while keeping individual reporting focused on transformational/high-impact applications (Key Considerations). This is OMB’s rationale, not an evaluation of completeness. ^v1

## Summary

This is the principal official public entry point for a civilian federal deployment map, with two different reporting units. The individual file describes agency projects, stages, vendors, outputs and selected assurance practices. The common-COTS file groups routine tasks, names products or services and gives user/license ranges. Neither unit directly represents a unique underlying model deployment. One product can appear in several task rows, and a product suite can route among several models.

The README’s 3,611 total includes all stages and cannot be treated as production deployment. The inventory excludes defence, intelligence and national security systems, plus other protected material. The public data also cannot establish that a listed fail-safe functions independently of the model or vendor. A locally retained snapshot exposes denominator and stage discrepancies with the README; retain both reported and calculated values without silently reconciling them. Product-string searches were exploratory only and are not reported here as developer concentration estimates.

## Key numbers

- 3,611 individual cases; 445 high-impact; 1,818 deployed/piloted in README Summary/table as of 2026-04-13.
- 900 COTS rows/45 distinct Agency strings in downloaded snapshot; see f 5 and inventory-check.ps 1.

## Methods and limits

- This session read documentation and selected records, not every description in the 3,611-row dataset.
- A reported license range is not active users, organization count or authority to execute actions. Missing high-impact-only fields are not proof of no oversight.
- Developer/model versions cannot be inferred from generic Copilot, Bedrock, Azure or chatbot product labels.

## 2026-10-19 - codex-1 - gpt-6 (Codex)

### Provenance and scope of this addition

Re-read the current official README, data dictionary and original consolidated CSV. The README remains explicitly as of April 13, 2026. Downloaded the current CSV into the lane run folder. This is an addition to the existing work, not a new inventory note. Later agency revisions are separate source records linked below.

### Facts

- Exact-category count is 445 records with is_high_impact equal to "High-impact"; do not include the distinct "Presumed High-Impact, but Not High-impact" category (110 records). Original consolidated data, calculated 2026-10-19 against the April 13 compilation. The 445 comprise 227 deployed, 140 pre-deployment, 23 pilot and 55 retired. These are all-stage entries, not 445 active deployments. ^f20261019c1-1

- High-impact entries by agency in this compilation: VA 215; DOJ 114; DHS 55; DOE 29; SSA 9; NCUA 5; Treasury 4; USDA 4; State 3; EPA 2; HHS 2; DOL 1; NASA 1; FDIC 1. Header/category quote: "High-impact" (is_high_impact field). Original agency/OMB data; local calculation 2026-10-19, compilation summary dated April 13, 2026. ^f20261019c1-2

- Among the 227 deployed high-impact records in this compilation, testing is Yes for 44, In-progress for 81 and blank for 102 (hi_testing_conducted); assessments are Yes for 36, In-progress for 90 and blank for 101 (hi_assessment_completed). Exact labels include "In-progress". Original compilation declarations, counted October 19; not a current compliance rate because OMB retained earlier agency versions. ^f20261019c1-3

- One record in the full compilation has "CAIO Waived": DOE-434's independent-review field. It is labelled "Not High-impact", so it is outside the 445-case high-impact denominator. Original compilation, checked October 19; the DOE April workbook verifies the full original answer but does not disclose reason or term. ^f20261019c1-4

### Edition limits and later source records

OMB's data-sourcing summary says its April 13 compilation fetched the January VA and DOE files. Later primary editions change safeguard answers and sometimes counts. See [[VA 2025 AI inventory - April 2026 compliance update]], [[DHS 2025 AI inventory - June 2026 revision]], [[DOE 2025 AI inventory - April 2026 revision and reported waiver]], [[DOJ 2025 AI use case inventory - current October 2026 file]], [[SSA 2025 AI inventory - April 2026 update]], and agency-labelled [[NASA FY26 individual AI inventory - May 2026]]. The public OMB repository found in this session is still the 2025 consolidation; no separate 2026 government-wide repository was found.

Retired status alone supplies no reason for ending a use. No row-level inference here establishes a termination caused by failure to meet minimum practices. Blank or in-progress fields in an older compilation do not establish post-deadline noncompliance. The reporting rule, including public waiver justifications and disclosure even for withheld use cases, is documented separately in [[OMB guidance on 2025 agency AI reporting]].
