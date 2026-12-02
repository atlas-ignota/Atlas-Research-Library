---
type: "source"
kind: "report"
title: "Part 573 Safety Recall Report 21V-846"
author: ["Tesla, Inc."]
issued: "2021-10-29"
publisher: "National Highway Traffic Safety Administration"
link: "https://static.nhtsa.gov/odi/rcl/2021/RCLRPT-21V846-7836.PDF"
report-number: "21V-846; SB-21-00-004"
accessed: "2026-10-19"
tier: 2
areas: ["AI security and control"]
topics: ["Product recalls and safety-stop implementation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Part 573 Safety Recall Report 21V-846

**Provenance.** Tesla's four-page regulatory filing; read the population, chronology and remedy.

**Who is behind it.** Manufacturer self-report filed with NHTSA, not independent installation verification.

## Facts

- The affected population was 11,704 vehicles on firmware 2021.36.5.2 (p.1). Quote: "Number of potentially involved : 11,704". As of October 29, 2021; original Tesla records. ^f1
- Tesla reports cancelling pending installs, disabling affected functions and/or reverting software within hours of October 24 complaints; corrective OTA rollout began October 25 (p.3). Quote: "In a matter of hours". Original manufacturer chronology. ^f2
- By October 29, all but 17 vehicles had installed the correction or later release: "more than 99.8%" (p.3). Original company-reported installation count, four days after rollout began. ^f3

## Views

No separate policy recommendation; Tesla reports validation and remedy adequacy without independent assurance.

## Summary

Central control allowed immediate containment followed by rapid remote correction. The selected early-access population and known firmware records favored reachability. Seventeen residual vehicles remained; the filing does not prove their state or durable impossibility of rollback.

## Key numbers

11,704 affected; 17 uncorrected as of filing; over 99.8% installed within four days of rollout (pp.1,3; f1–f3).

## Methods and limits

Company telemetry and chronology, no control group or outside inspection. Not a general OTA completion rate.

## 2026-10-19 — codex-1 — gpt-6

**Provenance.** Reread all four pages of the same original filing while reviewing FMVSS 127 and phantom-braking evidence. This remains one note for one work; existing topics are retained.

### Additional facts

- Firmware 2021.36.5.2, released October 23, 2021, introduced a communication disconnect between two onboard chips when waking from Sentry or Summon Standby modes. Inconsistent video neural-network operation could produce "negative object velocity detections" and false FCW/AEB events (p.2). Original Tesla diagnosis, as of the October 29 filing; no independent root-cause replication was reviewed. ^f4
- Tesla says containment on October 24 included cancelling pending installs, "disabling FCW and AEB on affected vehicles", and/or reverting software (p.3). That evening it reproduced the condition and developed 2021.36.5.3; corrective rollout began October 25, with FCW/AEB re-enabled on vehicles running it (p.3). These are separate manufacturer-reported containment, diagnosis, repair and restoration milestones. ^f5
- Tesla reported "We are not aware of any crashes or injuries related to this condition" (p.2). As of October 29, 2021; a company knowledge statement, not proof that no harm occurred. ^f6

### Additional interpretation and limits

This is an actual false-AEB software recall and temporary disablement, whereas the later PE22-002 closing memo explicitly separates its investigated ADAS deceleration from AEB. The filing's over-99.8% installation claim leaves 17 vehicles outside the corrected-version count and does not independently verify restored braking function or the interim risk of disabling collision protection. See [[NHTSA PE22002 - Tesla phantom-braking closure 2026]].
