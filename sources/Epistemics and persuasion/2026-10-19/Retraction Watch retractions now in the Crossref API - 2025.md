---
type: "source"
kind: "post"
title: "Retraction Watch retractions now in the Crossref API"
author: ["Rittman, Martyn"]
issued: "2025-01-29"
publisher: "Crossref"
doi: "10.13003/692016"
link: "http://dx.doi.org/10.13003/692016"
license: "https://creativecommons.org/licenses/by/4.0/legalcode"
tier: 2
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["Scientific publishing integrity and correction"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Retraction Watch retractions now in the Crossref API

**Provenance.** Read [Crossref's production integration announcement](https://www.crossref.org/blog/retraction-watch-retractions-now-in-the-crossref-api/); bib verified. Found through the acquisition documentation.

## Who is behind it
Crossref staff account of its own metadata service. Authoritative for announced interface behavior; promised benefits are not an external audit of downstream services.

## Facts
- Crossref announced production availability on January 29, 2025: "now available in Crossref’s REST API" (opening). Original release statement, distinct from September 2023 CSV/Labs access. ^f1
- The API distinguishes provenance with a source field: "publisher or retraction-watch" (Where can I see the retractions?). The same retraction can appear from both sources. Original schema description as of January 2025. ^f2
- The CSV remains separately available and is "updated on working days"; its record-id links to additional details such as retraction reasons (same section). Original service description, not a measured publication-to-ingestion delay. ^f3

## Views
- Rittman argues wider API distribution will make retractions easier for existing metadata consumers to pick up. Oransky calls integration a major step toward usability (opening and Where does the data come from?). These are infrastructure-provider expectations. ^v1

## Summary
The release adds Retraction Watch assertions to Crossref's production REST metadata, after the 2023 acquisition and interim CSV/Labs access. Crossref describes this as its first supplementation of metadata with an external third-party source. Retraction Watch curators gather notices from publisher sites, PubMed and other sources and manually check and annotate each entry.

The announcement explains how a consumer can identify a retraction relationship, distinguish publisher and Retraction Watch assertions, and join an assertion to the CSV record carrying reasons and further details. Duplicate assertions from different sources are allowed, so counting relationships without deduplication can overstate distinct retractions. The included example concerns the notice-side update-to relation; the separately noted 2026 deprecation notice illustrates updated-by on an original-paper record.

This is evidence that a production distribution route became available, not evidence of universal adoption. The page says services collecting Crossref metadata will see updates as they pick them up, leaving local refresh schedules and user-interface behavior unspecified. Its working-day CSV cadence likewise does not measure the time between a publisher posting a notice, a curator finding it, API enrichment, downstream ingestion, and a user receiving a warning. Those clocks require transaction or polling records beyond the release announcement.

## Methods and limits
- Primary service release documentation; no performance experiment, downstream coverage survey, or end-to-end latency distribution.
