---
type: source
kind: report
title: "Tropic Trooper’s Back: USBferry Attack Targets Air-gapped Environments"
author: ["Chen, Joey"]
issued: 2020
publisher: "Trend Micro"
link: "https://documents.trendmicro.com/assets/Tech-Brief-Tropic-Trooper-s-Back-USBferry-Attack-Targets-Air-gapped-Environments.pdf"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["Physical and removable-media channels across isolated computers"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Tropic Trooper’s Back: USBferry Attack Targets Air-gapped Environments

**Provenance.** Read Trend Micro's original technical brief, especially discovery, infection evolution and targets. The PDF supplies no visible issue day, so only its year is recorded; ESET dates its reference May 12, 2020. The publisher's companion webpage now yields a navigation shell rather than the article.

**Who is behind it.** Joey Chen, Trend Micro threats analyst, uses vendor telemetry, malware variants, scripts and recovered controller tools. The publisher sells security products. Military victim identities and original host-level records are not supplied.

## Facts

- Telemetry places this attack as "active since December 2014"; Trend Micro began tracking it "in 2018" (New findings). As of the 2020 report; original vendor observations, not a single machine's dwell time. ^f1
- An earlier PwC sample report provided the discovery lead (The discovery of the USBferry attack). Exact anchor: "PwC report". As of 2020; original account of the investigation; the earlier report was not read here. ^f2
- One version's fake installer was "sent via spam email"; subsequent USB propagation carries malware into isolated hosts (The evolution of USBferry’s infection, PH5.0 20141217). As of 2020; original reverse engineering. This is a version-specific chain, not proof every victim entered by email. ^f3
- Collection and outward transfer operate "through USB storage" (New findings; UF1.0 20160226). As of 2020; original analysis: disconnected hosts stage files on media and a connected infected host relays information to C2. No timed egress rate or total stolen volume is published. ^f4
- Investigators observed movement from a "military hospital" into the military's physically isolated network (Potential targets and targeted information). As of 2020; original vendor assertion, with underlying case records unpublished. ^f5

## Views

- Chen argues that related organizations with weaker controls provide footholds around better protected institutions; the report attributes targeting of defense and maritime documents from collection scripts and telemetry. Confidence is qualitative. ^v1

## Summary

USBferry combines removable-media propagation, tailored collection scripts and connected-host backdoors. Variants differ in packaging and residence in memory. Scripts inspect connectivity and topology, then copy selected documents to media when direct networking is unavailable. The report supports a long-running campaign family and a concrete cross-organization route, but supplies no verified per-host entry/discovery/cleanup interval. Software version strings are not independent timestamps of successful intrusion.

## Key numbers

- Campaign-family telemetry reaches December 2014; investigation began in 2018 (New findings).

## Methods and limits

- Vendor telemetry and malware reconstruction; no observed throughput benchmark or complete military incident chronology.
