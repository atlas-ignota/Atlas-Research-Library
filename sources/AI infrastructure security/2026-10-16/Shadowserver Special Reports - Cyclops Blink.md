---
type: "source"
kind: "post"
title: "Shadowserver Special Reports – Cyclops Blink"
author: ["The Shadowserver Foundation"]
issued: "2022-02-23"
publisher: "The Shadowserver Foundation"
link: "https://www.shadowserver.org/news/shadowserver-special-reports-cyclops-blink/"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Court-authorized remote malware removal","Durability and rebound after botnet takedowns"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Shadowserver Special Reports – Cyclops Blink

**Provenance.** Original reporting/distribution account, February 23 publication with updates through April 21, 2022. Read fetched article and its measurement caveats.

**Who is behind it.** Nonprofit telemetry and victim-notification organization. The infection dataset "was provided to Shadowserver" by an unnamed partner (Data Visualisation); its separate device-exposure scans are its own. Do not describe the entire infection series as independent Shadowserver scanning.

## Facts

- February 23 special report contained "1,573 unique victim IP addresses" considered likely infected and 25 C2 IPs; March 3 added 673 different IPs from February 24 (Special Report; update). Original distributed-data account as of those dates; cohorts and times differ. ^f1
- April 7/8 reported 553 likely infected IPs, April 12/13 537, and April 21 "511 IPs likely still infected with Cyclops Blink" in 270 ASNs/60 countries (dated updates). Original post-operation address observations as of April 21, 2022; not confirmed clean machines. ^f2

## Views

- Shadowserver urges local vendor-guided cleanup, patching and credential changes because residual infections/exposure remain. ^v1

## Summary

The updates document continuing visible infections after the FBI C2 intervention. They do not track a fixed host cohort or distinguish every voluntary cleanup from offline/address changes. Neither 1−511/1,573 nor a sum including the later 673 additions is a government-cleanup rate.

## Key numbers

1,573 initial likely infected addresses; 553→537→511 later observations (^f1–^f2).

## Methods and limits

Partner infection data plus separate exposure scans; changing address observations, not endpoint audit or collateral-health measurement.
