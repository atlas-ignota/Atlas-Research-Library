---
type: source
kind: report
title: "TZ-CERT Honeypot Weekly Report: Period 5th to 11th October 2026"
author: ["Tanzania Computer Emergency Response Team"]
issued: 2026-10-12
publisher: "TZ-CERT"
link: "https://www.tzcert.go.tz/report/TZCERT-HON-26-0115-honeypot-report-12th-october-2026/download"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Utility deception deployments and operating capacity"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
report-number: "TZ-CERT/WRHP/2026/41"
status: unreviewed
standing: noncanonical
---

# TZ-CERT Honeypot Weekly Report: Period 5th to 11th October 2026

**Provenance.** Four-page official weekly sensor bulletin, located via TZ-CERT's report archive; all pages read. Issue date follows the official download record; the PDF states its measurement week and report number.

**Who is behind it.** Tanzania's national CERT publishes its own honeypot counts and defensive recommendations. This is an operational bulletin, not a peer-reviewed attack-attribution study.

## Facts

- The reporting window is "5th to 11th October 2026" (p.1). Original contemporary telemetry report, issued October 12; §01 also counts 1,542,850 general network attacks. ^f1
- The bulletin states "A total of 184,746 ICS attacks were recorded" (p.3, §05). The preceding week had 669,509, giving the reported 72.4% fall. This is the operator's event category, not confirmed real-controller compromises. ^f2

## Views

- TZ-CERT recommends correlating the listed indicators with internal telemetry and updating IDS rules (§06, p.4); no quantified confidence or prevention outcome is given. ^v1

## Summary

The network reports industrial alongside web, malware and general network activity. Table 4 lists IEC104, Kamstrup and Guardian AST as well as SNMP/IPMI, with protocol and source rankings explicitly independent. The preceding week's ICS total was 669,509, making the reported fall 72.4%.

## Key numbers

- 184,746 ICS-category events this week / 669,509 prior week: §05.
- 1,542,850 general network attacks: §01; a different metric, not a distinct-victim count.

## Methods and limits

No sensor count, placement, start date, recurring licence cost, deduplication rule, payload-depth distribution or benign-scanner exclusion is supplied. No AI-agent attribution appears. Public reporting during this week is strong evidence of a current service, while deployment lifetime and financing need another source.
