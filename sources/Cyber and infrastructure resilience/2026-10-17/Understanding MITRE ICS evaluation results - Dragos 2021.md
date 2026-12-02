---
type: source
kind: report
title: "A Guide to Understanding the 2021 MITRE Engenuity ATT&CK Evaluations for ICS"
author: ["Dragos"]
issued: 2021-09
publisher: "Dragos"
link: "https://dragos.brightspotcdn.com/07/cc/11c60d08401a9fae3fffa5ca7a2f/executive-guide-mitre-engenuity-attack-ics-evaluations-report-09-21.pdf"
accessed: 2026-10-17
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["ICS intrusion detection evaluation and deployment evidence"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# A Guide to Understanding the 2021 MITRE Engenuity ATT&CK Evaluations for ICS

**Provenance.** Twelve-page vendor interpretation of MITRE's July 2021 ICS evaluation, last modified September 2021 (p. 12). Found through the results trail and read from fetch-source's complete PDF extraction. The cross-vendor table was corrupted in extraction, so printed pp. 2, 8 and 9 were rendered and visually checked before using row values.

**Who is behind it.** Dragos sells the evaluated product and helped develop the ICS ATT&CK ecosystem. This is a participant interpreting MITRE's evaluation and reporting its own alert aggregation and improvement work. Promotional claims about validation should be read accordingly.

## Facts
- The attack comprised "25 main steps" and 100 substeps (p. 7). As of July 2021; repeats [MITRE's evaluation](https://attackevals.mitre-engenuity.org/ics/triton/), whose historical result pages were inaccessible in this session. ^f1
- Dragos reports "35 composite analytics" that helped identify "63 of the 100" adversary substeps (p. 9 prose). As of the evaluation; original vendor account. This is analytic coverage, not a count of separate attacks caught. ^f2
- The small evaluation network failed to trigger its "ICMP Sweep Notification" because the asset-count threshold was not met (p. 10). As of the evaluation; original vendor-reported detection miss. ^f3
- Dragos "did not directly identify" PowerShell OpenSSH as command-and-control, although the creation command was recoverable from host logs (p. 10). As of the evaluation; original vendor-reported gap between telemetry and direct detection. ^f4
- The reproduced results distinguish "Analytic Coverage" from "Visibility" (p. 2 table headings). As of July 2021; vendor reproduction of MITRE scores, not independent rescoring. Values below were checked visually against each row/column; denominators are those displayed and must not be silently equalized. ^f5

| Participant | Detection count | Analytic substeps | Telemetry substeps | Visible substeps |
|---|---:|---:|---:|---:|
| Dragos | 156 | 63/100 | 93/100 | 93/100 |
| Armis | 140 | 50/100 | 90/100 | 90/100 |
| Claroty | 70 | 25/50 | 45/50 | 45/50 |
| Microsoft | 129 | 33/100 | 96/100 | 96/100 |
| Institute for Information Industry | 79 | 25/100 | 54/100 | 72/100 |

## Views
- Dragos advocates deeper analytic context and granular per-network threshold tuning. Its planned improvements include CIP forced-value visibility, an explicit SSH/nonstandard-port detection and tunable ICMP thresholds (p. 10). These are plans at publication, not verified later fixes. ^v1

## Summary
The guide describes a burner-management range with distinct control and safety halves, each using a ControlLogix 1756-L71/B LOGIX5571 controller, v20.54, plus engineering workstation and HMI (p. 6). Physical destruction was an emulated endpoint in a fictional facility, not damage in an operating plant.

The distinction between layers of detection is the useful part of the vendor account. MITRE's visibility measure includes minimally processed telemetry; analytic coverage counts substeps with contextual detections. Dragos's own p. 9 prose states that 35 aggregated analytics helped identify 63/100 adversary substeps. This is materially different from saying every recorded action would trigger a useful investigation. The source supplies concrete failure mechanisms: an ICMP scan below a fixed threshold; host evidence of an OpenSSH command without an explicit C2 interpretation; and incomplete identification of specific PLC tag values being forced through CIP (p. 10).

## Key numbers
- Executed/scored scenario: 25 main steps, 100 substeps (p. 7).
- Vendor aggregation: 35 composite analytics, covering 63/100 substeps (p. 9 prose; repeated in f2).
- Participant score table: vendor reproduction on p. 2, visually verified (f5); these are overlapping coverage categories, not mutually exclusive buckets.

## Methods and limits
A participant's selected interpretation of a collaborative known-scenario evaluation. Raw data volume and alert aggregation do not measure false positives, elapsed response time or person-hours. The displayed scores have different denominators and data-source coverage; no product ranking follows from them. MITRE's own [[Inaugural ATT&CK Evaluations for ICS Release - TRITON 2021]] says statistical error rates were not collected.
