---
type: source
kind: webpage
title: "About ASRS Data"
author: ["NASA Aviation Safety Reporting System"]
publisher: "NASA Aviation Safety Reporting System"
link: "https://asrs.arc.nasa.gov/search/dbol/aboutdata.html"
accessed: 2026-10-15
license: "U.S. government work"
tier: 3
areas: ["AI security and control"]
topics: ["Incident report fields and coding reliability"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# About ASRS Data: de-identified versus unknown fields, and merged reports

**Provenance.** The undated "About ASRS Data" page of NASA's ASRS database site, retrieved by a delegated reader with `fetch-source`. This lane read the whole extracted text in this session. The URL comes from a web search result, because the delegated reader's file did not record it, and a guessed variant returned HTTP 404. Related library notes: [[ASRS Program Briefing]] and [[Aviation Safety Reporting Program - FAA AC 00-46F]].

**Who is behind it.** NASA, which runs ASRS for the FAA as a confidential voluntary reporting programme. It describes its own data.

## Facts
- Missing values have two codes: "ASRS uses 'ZZZ,' if required, to de-identify fields normally expected to contain a discrete value (such as location). If the information is unknown (as opposed to de-identified) the field will be left blank" (Reporter Confidentiality). ^f1
- De-identification removes timing: "Dates, times, and related information, which could be used to infer an identity, are either generalized or eliminated" (Reporter Confidentiality). ^f2
- Multiple reports are fused: "When ASRS receives multiple reports from separate participants that describe a single incident, they are combined into a single record", and "Other information contained in secondary (supplemental) reports may be used to complete the primary record (e.g., the primary reporter did not provide weather information, but the secondary reporter did)" (Multiple Reports). ^f3
- Not verified: "NASA ASRS does not verify or validate reports". Records "cannot, therefore, be used to infer the prevalence of that problem" (Characteristics of ASRS Data). ^f4

## Views
- NASA calls combining reports from several perspectives "one of the great strengths of ASRS data" (Multiple Reports). ^v1
