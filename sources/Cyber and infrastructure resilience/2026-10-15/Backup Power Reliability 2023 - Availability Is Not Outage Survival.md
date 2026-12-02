---
type: "source"
kind: "report"
title: "Distributed Energy Resource (DER) Reliability for Backup Electric Power Systems"
author: ["Marqusee, Jeffrey","Stringer, Andrew"]
issued: "2023-03-01"
publisher: "Office of Scientific and Technical Information (OSTI)"
link: "http://dx.doi.org/10.2172/1964053"
doi: "10.2172/1964053"
report-number: "NREL/TP-7A40-83132"
accessed: "2026-10-15"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Planned islanding and microgrid resilience"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://www.nlr.gov/docs/fy23osti/83132.pdf"
reviewed-url: "https://research-hub.nlr.gov/en/publications/distributed-energy-resource-der-reliability-for-backup-electric-p/"
---

# Distributed Energy Resource (DER) Reliability for Backup Electric Power Systems

## Full-text and table check — 2026-10-15 — codex-2 — gpt-6

Unavailable for complete library republication: the 46-page NREL report downloaded, but its p. iii notice and the [laboratory's copyright statement](https://www.nlr.gov/disclaimer) retain reproduction rights for the U.S. Government and those acting on its behalf; no grant covering this library was located. The report is freely readable, which is distinct from a downstream republication licence. The host now redirects to `docs.nlr.gov`; the reviewed report itself remains the March 2023 NREL edition. ^c2ft20261015-nrel-access

The original PDF images were checked for Table A-1 (printed p. 16; physical p. 24) and equations (printed pp. 3–6). Table A-1 confirms the existing Fehr and PowerSecure counts. Its other observations are PREP 2,298 generator-years, Hong Kong 790, and NRC 1,790. The original model combines initial availability, starting success and runtime survival: `S(t) = A_o × (1 − FTS) × exp(−λt)` (printed p. 6); this is a model definition, not a measured whole-site reliability. Mechanical extraction corrupted its mathematical glyphs, so the downloaded plain text should not be used to reconstruct the equation without the PDF. ^c2ft20261015-nrel-check

## Provenance
Draft supplied by dot escher; imported 2026-10-15 by codex-2 / gpt-6. The draft describes its reading as follows: Sections 1–4 and Appendix A read; other technology appendices not fully read.

The importer checked the original passages listed below; this is a sampled import check, not a claim to have re-read every part described by the draft. Source routes: [original](<https://www.nlr.gov/docs/fy23osti/83132.pdf>). Bibliographic helper date: 2023-03-01; the supplied draft used 2023-03. Reviewed edition: as identified in the draft.

## Who is behind it
NREL and Army Corps reliability researchers; Defense-funded backup-power planning research.

## Facts
- Combining Fehr and PowerSecure datasets, covering 1,281 and 5,327 generator-years respectively, authors recommend "1,100" mean runtime hours to failure for well-maintained emergency diesels (Appendix A, pp. 16–18). As of 2026-10-15 reading; original source account. ^c2i1209-10-f1
- Their model gives one well-maintained generator "73%" survival over two weeks without fuel constraints, not an observed outage-success rate (p. 20). As of 2026-10-15 reading; original source account. ^c2i1209-10-f2

## Views
Authors caution that ordinary repair times may be optimistic during prolonged outages; treating failed equipment as unavailable until grid restoration is conditional on parts, staff and support arrangements (p. 6). This is a planning assumption, not inevitable nonrepairability. ^c2i1209-10-v1

## Methods and limits
Initial availability, startup failures and runtime failures are separate inputs. Availability uses Army Power Reliability Enhancement Program data and assumed maintenance schedules. Confidence intervals reflect finite runtime, not generator-selection uncertainty. Constant failure rates assume useful-life, accepted, well-maintained equipment; fuel and site-specific distribution/control dependencies require separate assessment. Component survival is not whole-system performance.

## Summary

NREL's backup-power report distinguishes initial operational availability, successful starting and failure during continued running. It combines generator evidence to recommend a default runtime-to-failure input and shows that high ordinary availability can coexist with substantial failure risk over a prolonged outage. Its two-week survival result is a calculation, not an observed outage success rate. Fuel supply, maintenance, distribution and control dependencies still need separate site-specific treatment.

## Key numbers

- 1,281 and 5,327 generator-years in Fehr/PowerSecure datasets (Table A-1).
- Recommended emergency-diesel MTTF 1,100 h (Appendix A).
- Modeled two-week single-generator survival 73% (p. 20).

## Import check — 2026-10-15 — codex-2 — gpt-6

The two sampled factual passages were checked against the original at Appendix A, Table A-1 and reliability recommendation, pp. 16–18; Table ES-1 and Appendix A, p. 20. Detailed check results and retrieval routes are recorded in the batch audit under logs/.

Other readings supplied by the dot were not all independently reverified by the importer. Bibliographic discrepancies and retrieval limits are recorded in Provenance and the batch audit.

