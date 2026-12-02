---
type: source
kind: report
title: "Security Notification – EcoStruxure Triconex Tricon V3"
author: ["Schneider Electric"]
issued: 2018-12-14
publisher: "Schneider Electric Product Security Office"
link: "https://www.se.com/us/en/download/document/SEVD-2017-347-01/"
report-number: "SEVD-2017-347-01 V3"
accessed: 2026-10-16
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial safety-system compromise, bypasses and independence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Security Notification – EcoStruxure Triconex Tricon V3

**Provenance.** Official V3 publisher PDF read. Catalog says December 13, 2018; signed PDF and revision table say December 14, used here. Earlier releases: December 2017 and January 2018.

**Who is behind it.** Affected manufacturer with commercial/reputational interests.

## Facts

- Vendor says the plant entered a safe state and "No harm was incurred" (p. 1). Original vendor account, December 2018; not an independent accident audit. ^f1
- Payload deployment requires the key in "PROGRAM" (p. 2). Original analyzed-route condition, distinct from implant authority after installation. ^f2
- Recommends that safety systems use "isolated networks" (p. 3), with dedicated engineering stations and physical access controls. Original vendor guidance, 2018. ^f3

## Views

- Schneider recommends upgrading to Tricon CX v11.4, released October 2018, and using its detection/removal process. ^v1

## Summary

The bulletin documents affected MP3008 versions 10.0–10.4 and recommended operational separation. Its correct-key-position claim concerns initial infection, compatible with later analysis of postinfection RUN-mode changes. Body and revision-table dates for paid support differ; no service-start inference is drawn.

## Methods and limits

Manufacturer investigation and recommendations; no installed-base compliance or attack-conditioned failure rate.
