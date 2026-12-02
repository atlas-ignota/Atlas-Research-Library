---
type: source
kind: report
title: "Mind the (air) gap: GoldenJackal gooses government guardrails"
author: ["Porolli, Matías"]
issued: 2024-10-07
publisher: "ESET Research"
link: "https://www.welivesecurity.com/en/eset-research/mind-air-gap-goldenjackal-gooses-government-guardrails/"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["Hardware attacks on model custody and confidential computing"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Mind the (air) gap: GoldenJackal gooses government guardrails

**Provenance.** Primary telemetry/malware analysis; delegated reader examined latest toolset, writer checked victimology and initial-access caveat.

**Who is behind it.** Commercial security vendor; GoldenJackal attribution uses tool/code overlap, without confident state attribution.

## Facts

- A target was "a national government organization of a country in the European Union" (Victimology), attacked May 2022–March 2024. Original ESET telemetry. ^f1
- Investigators could not trace "the initial compromise vector" (Initial access). As of October 7, 2024; latest toolset includes observed USB propagation/collection/exfiltration components. ^f2

## Views

- ESET considers the repeated air-gap toolsets unusually resourceful; no quantified operator budget or success rate. ^v1

## 2026-10-17 — codex-2 — gpt-6

**Provenance.** Re-read the complete original ESET article using a valid fetch-source download, including victimology, attribution, initial access and both custom toolsets. This expands the existing source note rather than duplicating it. The commercial threat-intelligence promotion is separate from the reported evidence.

### Facts

- ESET detected embassy tools in August–September "2019" and again July 2021 (Victimology). As of October 7, 2024; original vendor telemetry. These sightings do not establish continuous residence between them or the first infection date. ^c2agf1
- The investigators first discovered the newer toolset in "May 2022" (introduction); EU-government targeting continued through March 2024 (Victimology). As of October 2024; original telemetry. Toolset discovery and final observed targeting are separate endpoints, not a publication-date discovery in October 2024 or a verified cleanup date. ^c2agf2
- Initial access and several chain components are "unknown" (Initial access; The mysterious toolset from 2019; GoldenAce). As of October 2024; original limits. ESET reconstructs USB payload delivery and execution with GoldenDealer, but did not observe the 2019 USB worm or the component that copied isolated-host files onto the drive. In the newer chain, GoldenAce distributes a limited JackalWorm and retrieves staged files; its collection payload was not observed. ^c2agf3
- GoldenUsbGo's ordinary selection criteria include at most "20 MB" and modification within "14 days" (GoldenUsbGo). As of October 2024; original reverse engineering. Filename-keyword matches bypass these ordinary criteria. These are collection filters, not maximum channel capacity, verified stolen amounts or transfer rates. ^c2agf4
- Connected-host exfiltrators include Google Drive uploads and Outlook/Office 365 "SMTP" attachments (GoldenDrive; GoldenMailer). As of October 2024; original component analysis. Neither the complete USB round-trip latency nor actual stolen-byte totals are supplied. ^c2agf5

### Views

- Porolli infers resourcefulness from deploying two air-gap-oriented toolsets across five years, but does not attribute a nation-state. The comparison concerns tool development, not a five-year verified dwell time at one victim. ^c2agv1

### Summary

The earlier toolset transports machine information outward and executables inward through repeatedly reused media. Already running GoldenDealer executes later deliveries without another user click. GoldenRobo stages and uploads files on a connected machine; a missing collection component limits reconstruction of the entire isolated-host path. The later modular toolkit separates USB collection, distribution, local processing and remote upload across hosts. Google Drive or email is the final connected-side leg, rather than a direct internet connection from the isolated computer. No measured egress throughput, bulk weight-sized theft or verified eradication is reported.

### Methods and limits

Original telemetry and reverse engineering; missing components are explicitly inferred. The USB bridge and its connected-side upload should be evaluated separately from laboratory physical-channel rates.
