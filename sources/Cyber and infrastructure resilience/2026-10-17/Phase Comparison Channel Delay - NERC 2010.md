---
type: "source"
kind: "report"
title: "Phase Comparison Relay Protection Systems – Channel Delay"
author: ["North American Electric Reliability Corporation"]
issued: "2010-10-21"
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/globalassets/programs/event-analysis/lessons-learned/ll20101003-phase-comparison-relay-protection-systems---channel-delay.pdf"
report-number: "LL20101003"
tier: 3
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid protection redundancy and common-cause dependencies"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Phase Comparison Relay Protection Systems – Channel Delay

## Provenance
Original anonymized NERC field lesson, published October 21, 2010. Found in NERC's protection-event catalogue and read completely. Neither the utility nor the event date is disclosed.

## Who is behind it
NERC reports a transmission owner's event investigation and post-event channel tests. Those tests support the channel-asymmetry finding, but raw records, vendors and exact delays are not supplied. This is incident evidence, not a carrier-wide failure estimate or a new mandatory requirement.

## Facts
- The phase-comparison scheme used round-trip measurements divided by two to estimate one-way delay. Its channel traversed three digital networks: "Two of these networks were owned and maintained by third-party providers." (p.1, Details). Original field account published 2010-10-21; post-event testing established differing delays in the two directions. ^f1
- The asymmetry made a relay classify an external fault as internal, "causing an erroneous trip of the 345 kV line it was installed to protect." (p.1, Details). Original event finding, same publication date; not a missing-trip or malware incident. ^f2
- The owner replaced this scheme with permissive overreach protection using dedicated channels and eliminated leased third-party channels for the affected line (p.1, Corrective Actions). Exact confirming fragment: "eliminated the use of leased, third-party channels." Original reported action as of publication, with no later effectiveness assessment. ^f3

## Views
- NERC recommends assessing delay variation when selecting channels for time-sensitive comparison schemes (p.1, Lesson Learned). Its concern applies to end-to-end routing and provider control, rather than establishing that all leased or packet channels are unsuitable. ^v1
