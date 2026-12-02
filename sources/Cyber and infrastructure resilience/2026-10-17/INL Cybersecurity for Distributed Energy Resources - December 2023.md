---
type: source
kind: report
title: "Cybersecurity for Distributed Energy Resources: All Hazards Approach to Grid Modernization"
author: ["Culler, Megan"]
issued: 2023-12-07
publisher: "Idaho National Laboratory"
link: "https://inldigitallibrary.inl.gov/content/uploads/50/2026/04/Sort_90939.pdf"
report-number: "INL/MIS-23-75700"
accessed: 2026-10-17
tier: 3
areas: ["Cyber and infrastructure resilience"]
topics: ["Planned islanding and microgrid resilience"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Cybersecurity for Distributed Energy Resources: All Hazards Approach to Grid Modernization

## Provenance

INL presentation, found through decentralized blackstart searches. Read title, architecture background and physical PDF slides 28–29; broader deck not fully reviewed. The old `/sites/sti/sti/` URL redirects to this official copy.

## Who is behind it

Megan Culler identifies herself as an INL Infrastructure Security power engineer. Laboratory presentation of its research, not an independent test report.

## Facts

- Slide 29 reports "Six distributed agents" running on Raspberry Pis, two grid-forming battery sources and four controllable SEL 751 switches. Original laboratory demonstration claim, 7 December 2023. ^f1
- It reports successful recovery from a manually opened switch and an oversized-load failed start, followed by success on the "second attempt" (slide 29). Original lab demonstration, December 2023; no persistent adversary reported. ^f2

## Views

- Slide 28 proposes devices ahead of inverters that collaboratively verify or reject control commands. A separate architectural proposition; the deck does not establish that this verifier protected the slide-29 blackstart demonstration. ^v1
