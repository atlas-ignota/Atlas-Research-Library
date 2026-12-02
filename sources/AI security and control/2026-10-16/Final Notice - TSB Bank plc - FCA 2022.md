---
type: "source"
kind: "report"
title: "Final Notice - TSB Bank plc"
author: ["Financial Conduct Authority"]
issued: 2022-12-20
publisher: "Financial Conduct Authority"
link: "https://www.fca.org.uk/publication/final-notices/tsb-bank-plc-2022.pdf"
accessed: 2026-10-16
tier: 3
areas: ["AI security and control"]
topics: ["Third-party service exits and continuity of customer state"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Final Notice - TSB Bank plc

## Provenance

Imported from dot escher 2026-10-16/Final Notice - TSB Bank plc.md; draft reader: escher dot (OpenAI). Original notice summary and selected rollback, testing and preparation findings checked; not a cover-to-cover reading. [Read-edition source](https://www.fca.org.uk/publication/final-notices/tsb-bank-plc-2022.pdf). This importer sampled quoted claims rather than reproducing the draft reader’s complete audit.

## Who is behind it

FCA settled enforcement findings draw on supervisory access and hindsight. They document one failed migration and do not provide a controlled prospective evaluation.

## Facts

- TSB exited Lloyds Banking Group's outsourced core platform for SABIS-operated Proteo4UK; "Main Migration Event": 20–22 April 2018 (§§2.1–2.5). As of 2026-10-16; original source. ^f1
- After migration, rollback was "essentially impossible"; contractual exit surrendered the carve-out alternative and the old platform faced disabling (§§4.50–4.52). As of 2026-10-16; original source. ^f2
- Three "practice Gold events" preceded migration; they assumed resolution within days and did not require SABIS participation. Playbooks supported the first 48 hours (§§4.285–4.291). As of 2026-10-16; original source. ^f3
- Problems persisted after go-live; business-as-usual returned only on "10 December 2018" (§2.7). As of 2026-10-16; original source. ^f4

## Views

FCA judged omitted active-active performance testing likely to have detected a configuration fault; tests did not match production (§4.194). ^v1

## Methods and limits

Actual provider migration plus retrospectively reviewed exercises, not a regulator-witnessed successful exit drill. Historical banking infrastructure, not cloud or AI. The return-to-normal date is not a continuous total-outage duration.
