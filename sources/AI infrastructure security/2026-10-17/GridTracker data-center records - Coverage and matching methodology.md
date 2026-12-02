---
type: "source"
kind: "webpage"
title: "GridTracker API documentation: data center facilities, official records and snapshot limitations"
author: ["GridTracker"]
publisher: "CS Technology Ventures, LLC"
link: "https://www.gridtracker.io/api-documentation"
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
# GridTracker data-center records: coverage and matching methodology

## Provenance
Read the facility/record schemas, aggregation rules and snapshot limitations from the vendor's public documentation. Counts refer to named snapshot 2026-10-01-ac2cac2f6836, accessed 2026-10-17. API requires a key; no key was requested or used and records were not independently enumerated. Condensed for reproduction limits.

## Who is behind it
Commercial infrastructure-data vendor; footer names CS Technology Ventures, LLC. All counts and matching descriptions below are vendor self-reports, without a published outside audit.

## Facts
- It reports 12,999 building records, excluding 49 campus aggregates: "one building" (§Data center facilities). Of those buildings, 10,281 are directory-only, with no official record (§Snapshot). Original self-description, October snapshot. ^f1
- Of 11,122 official documents, 460 remain unmatched; 336 link to campuses rather than buildings: "facilityId: null" (§Official records). These are documents, not missed facilities. Original same snapshot. ^f2
- Matching uses "coordinates, address and company" (§Snapshot), admitting splits and merges; grouping-confidence fields are unpopulated. Original method, same snapshot. ^f3
- The facility MW field takes the largest source value and may be "generator nameplate rather than the load" (§Snapshot). Record-level itLoadMw is separate (§Record fields). Original schema, same snapshot. ^f4

## Views
- GridTracker says absent records establish only its collection gap, not absence of a permit (§Snapshot). ^v1

## Summary
This supplies a documented facility–document matching model with retained unmatched records. US/Canada coverage and directory-only buildings are explicit. Requested generation/storage queue entries are a separate dataset from data-centre load evidence.

## Key numbers
Counts and populations are in f1–f2; no compatible national IT-MW total is established by this documentation.

## Methods and limits
Reader assessment: heuristic joins and maximum-value capacity resolution need source-level checks. Building counts, document matches and campus links have incompatible denominators. A claimed-capacity ceiling is not a measured engineering upper bound. No matching precision, recall against a comprehensive register, or independent error distribution is provided. Access dates and version hashes should accompany any future export.
