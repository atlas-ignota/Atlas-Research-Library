---
type: "source"
kind: "report"
title: "Current Efforts - Google"
author: ["National Security Agency"]
publisher: "National Security Agency; public copy hosted by ACLU"
link: "https://assets.aclu.org/live/uploads/document/foia/NSA_Powerpoint_Slide_-_Google_Cloud_Exploitation.pdf"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Datacentre transport encryption and interception boundaries"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Current Efforts - Google

**Provenance.** Read the one-slide PDF visually; extracted text omits the handwritten labels. Found through the MUSCULAR disclosure. ACLU calls it "Google Cloud Exploitation". Its October 30, 2013 webpage date is a publication date, not a verified creation date, so issued is omitted. Full text unavailable under library rules: the slide bears "TOP SECRET//SI//NOFORN".

**Who is behind it.** NSA Special Source Operations presentation artifact, not a company architecture specification or a complete interception plan.

## Facts
- The sketch places public-internet SSL connections at a Google Front End: "SSL Added and removed here!" (p.1, handwritten annotation). Undated historical depiction, publicly released October 30, 2013; original agency artifact. ^f1
- Its internal Google-cloud side, including linked data-centre boxes, is labeled "Traffic in clear text here." (p.1). Same date/status; original depiction. ^f2

## Views
No separately reasoned assessment appears on the slide. ^v1

## Summary
The artifact distinguishes user-to-edge SSL from traffic within Google's internal cloud. It supplies a concrete trust-boundary diagram behind the reporting, without establishing an SSL cryptanalytic break. Its arrows alone do not identify the tap site, capture duration, or traffic coverage.

## Key numbers
No measured capture quantity.

## Methods and limits
Visual reading establishes annotations that the PDF converter loses. Names on a historical cloud diagram must not be read as present-day Google Cloud product guarantees.
