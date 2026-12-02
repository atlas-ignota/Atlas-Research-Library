---
type: source
kind: report
title: "Jumping the air gap: 15 years of nation-state effort"
author: ["Dorais-Joncas, Alexis","Muñoz, Facundo"]
issued: 2021-12-01
publisher: "ESET Research"
link: "https://web-assets.esetstatic.com/wls/2021/12/eset_jumping_the_air_gap_wp.pdf"
accessed: 2026-10-17
tier: 1
areas: ["AI infrastructure security"]
topics: ["Physical and removable-media channels across isolated computers"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Jumping the air gap: 15 years of nation-state effort

**Provenance.** Read the December 2021 white paper, especially §§1–4, 6 and campaign appendices; found from the assigned question. The [companion announcement](https://www.welivesecurity.com/2021/12/01/jumping-air-gap-15-years-nation-state-effort/) supplies the day and byline spelling. Valid PDF retrieved; public full-text republication permission was not established.

**Who is behind it.** ESET malware researchers synthesize reports from over ten organizations and add technical analysis. Commercial endpoint-security perspective; visibility inside disconnected networks is inherently incomplete. Three frameworks come from leaked documentation rather than recovered samples (§3); do not count every entry as an observed breach.

## Facts

- The survey counts "17" frameworks (§2, p.5). As of December 2021; original synthesis, not seventeen independently confirmed victim incidents. ^f1
- Its executive finding is "All the frameworks used USB drives" (§1, p.4). As of December 2021; synthesis of cited campaign reports. This is the physical carrier, not a measured throughput. ^f2
- "Over 75%" used malicious LNK or autorun files for initial execution or internal movement (§1, p.4). As of December 2021; original survey classification. ^f3
- Physical covert-channel literature had "no peer-reviewed case" publicly analyzed and disclosed in the wild (§4.4, p.23). As of December 2021; a bounded literature finding, not proof of absence. ^f4
- Timeline intervals may be "approximated or inferred" (§3, p.7); isolated hosts "do not send such telemetry" (§6, p.30). As of December 2021; original methodological caveats, not measured dwell-time statistics. ^f5

## Views

- Dorais-Joncas and Muñoz prioritize controlling removable media and execution, patching and recognizing reconnaissance patterns before specializing in exotic physical channels (§5). Their reasoning is observed technique prevalence; no comparative effectiveness trial is supplied. ^v1

## Summary

The report distinguishes frameworks operated through an internet-connected intermediary from tools requiring an operator on the ground. USB media can carry malware, commands and stolen information on separate journeys. Roughly half the frameworks support only outward information flow; bidirectional protocols vary in flexibility (§4.4). Campaign appendices identify components and known gaps, making the report a strong citation map. It does not supply measured bulk-transfer rates, uniform discovery delays or a denominator of all attempted breaches.

## Key numbers

- 17 frameworks; over 75% used LNK/autorun techniques (pp.4–5). These are framework counts, not host counts.

## Methods and limits

- Retrospective public-report synthesis with additional reverse engineering; publication and telemetry selection bias. Campaign periods, programmed expiry and surviving infections are different clocks.
