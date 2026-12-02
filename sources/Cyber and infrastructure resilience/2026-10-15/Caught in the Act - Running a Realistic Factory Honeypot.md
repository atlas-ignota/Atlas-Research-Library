---
type: source
kind: report
title: "Caught in the Act: Running a Realistic Factory Honeypot to Capture Real Threats"
author: ["Hilt, Stephen","Maggi, Federico","Perine, Charles","Remorin, Lord","Rösler, Martin","Vosseler, Rainer"]
issued: 2020
publisher: "Trend Micro Research"
link: "https://documents.trendmicro.com/assets/white_papers/wp-caught-in-the-act-running-a-realistic-factory-honeypot-to-capture-real-threats.pdf"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["ICS honeypot realism and detection"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Caught in the Act: Running a Realistic Factory Honeypot to Capture Real Threats

**Provenance.** Original 62-page research report; read design, collection, incident accounts and conclusion, with emphasis on pp.6–10 and 57–60. Found through utility-honeypot reporting; this is a fictitious factory, not a named utility deployment.

**Who is behind it.** Trend Micro researchers built and monitored the environment. Vendor-funded research serves both threat intelligence and publicity; the report supplies unusually detailed design and timelines.

## Facts

- Collection ran "from May 6 to Dec. 31, 2019" (p.59). Original measurement; Table 6 reports 9,452 distinct IPs, including 610 recognized scanners. ^f1
- In December a visitor "stops the conveyor belt" (p.59 timeline), within the simulated factory. Original observation; the report also documents Crysis and Phobos infections. ^f2

- The design used "four PLCs from three different brands" (p.6). Original build description for the 2019 experiment, distinct from visitor counts. ^f3

## Views

- The authors argue weak exposed remote access invites compromise, while acknowledging their deliberately insecure setup (p.60). This is an exposure warning, without a representative industry risk estimate. ^v1

## Summary

Four physical PLCs from three vendors supported a fabricated business with HMI, robotics and engineering workstations. Most direct PLC traffic resembled scanners; deeper interactions occurred through remote desktops and HMI actions. The engineering workstation received no attacks despite reused credentials, and only one potential lateral-movement attempt was observed.

## Key numbers

- Four PLCs: p.6; 9,452 IPs / 610 scanners: p.59.
- May–December 2019 observation; no total research cost disclosed.

## Methods and limits

An exposed, manipulated environment with resets and changing accessibility, not uninterrupted surveillance of an ordinary factory. IPs and incidents do not identify independent actors. No AI-agent attribution or real-plant first warning. The lengthy publication is useful as a methods lead; this abbreviated note avoids reproducing its narrative.
