---
type: "source"
kind: "dataset"
title: "U.S. Data Center Permits and Power Development Tracker"
author: ["SAVRN"]
publisher: "SAVRN IP Holdings LLC"
link: "https://savrn.com/data-center-permits-tracker"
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
# U.S. Data Center Permits and Power Development Tracker

## Provenance
Read the live helper snapshot's headline, FAQ and methodology, with sampled row descriptions; not all thousands of rows. The live October 17 snapshot differs markedly from search-engine September snippets; only live counts below are adopted. No publication date inferred.

## Who is behind it
SAVRN IP Holdings LLC markets AI campuses and infrastructure services alongside this tracker. Vendor self-report, not independently audited national coverage.

## Facts
- It reports 708 data-centre/substation permits: 583 and 125 respectively, from 80 feeds across 27 states: "building and land-use permits" (FAQ). Original aggregation, as of 2026-10-17; these are permits, not unique facilities. ^f1
- Data sources include local portals, seven ISO/RTO files, EIA-860M, NRC and EPA ECHO (§Methodology). Engine frequency: "every hour"; source cadence varies. Original method disclosure, same access. ^f2
- Generation/storage queue MW are "requested capacity, not built capacity"; withdrawn, in-service and transmission-service entries are excluded (§Methodology). Original accounting rule. ^f3
- Large-load documents use inconsistent populations: "There is no single national count" (FAQ). Original interpretive caution; same access. ^f4

## Views
- SAVRN displays operator large-load figures side by side rather than adding overlapping populations (FAQ). ^v1

## Summary
This supplies public-record discovery feeds rather than a reconciled facility census. Generator inventories, load requests, permits and EPA registrations remain separate evidence types. Feed expansion explains why an old indexed count can differ from today's page.

## Key numbers
See f1. No homogeneous facility IT-MW total follows from these permit or requested-power counts.

## Methods and limits
Reader assessment: classification precision, site deduplication error and matched/missed facility populations are not quantified in the read text. The building-feed rule excludes standby generators, so it should not be treated as a comprehensive air-permit-generator inventory. Generation queue MW cannot become data-centre grid-connection MW without a separate linkage. Existing [[NYISO public interconnection queue - Load projects October 2026]] provides the primary schema for that queue.
