---
type: "source"
kind: "report"
title: "Failures of Undervoltage Output Circuit Boards in the Westinghouse-Designed Solid State Protection System"
author: ["U.S. Nuclear Regulatory Commission"]
issued: "1991-09-10"
publisher: "U.S. Nuclear Regulatory Commission"
link: "https://www.nrc.gov/documents-reports/generic-communications/information-notices/1985/in85018s1"
report-number: "NRC Information Notice 85-18, Supplement 1"
accessed: "2026-10-19"
tier: 2
areas: ["AI security and control"]
topics: ["Nuclear reactor shutdown reliability and common-cause failure"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Failures of Undervoltage Output Circuit Boards in the Westinghouse-Designed Solid State Protection System

**Provenance.** Original NRC information-notice supplement, read completely from the NRC page. Found through later trip-breaker-failure searches. The underlying Harris LER was not acquired; this note reports the NRC account, not an unread licensee report.

**Who is behind it.** NRC Office of Nuclear Reactor Regulation, Division of Operational Events Assessment. Reports an NRC inspection/licensee investigation and earlier Westinghouse advice. Vendor claims about a modified card remain vendor claims.

## Facts

- Harris 1 automatically tripped from 100% power on June 3, 1991 after a spurious low-flow signal during transmitter surveillance. Operators verified "all control rods had fully inserted" before discovering A breaker remained closed (Description, p.1). Original NRC account as of September 10, 1991. The other train achieved shutdown; this was not total failure to scram. ^f1
- Discovery was "about 22 seconds after the automatic trip signal was generated"; the breaker was then opened manually (p.1). This measures recognition of a failed redundant breaker, not 22 seconds of continued criticality. Exact full-insertion and manual-breaker-opening times are unstated. Original 1991 account. ^f2
- A failed shared UV output card prevented both UV and shunt actuation for A breaker. The notice calls these "a diverse means of opening the RTB" (p.2), yet both depended on that card interrupting power. Original design/inspection explanation. ^f3
- NRC found manual-cycling post-maintenance tests missed the automatic path: "The UV output driver card was not functionally tested" (p.3). Earlier maintenance jumpers apparently shorted the card. Harris had declined the offered fused replacement card while adopting procedural precautions. Original inspection findings, 1991. ^f4
- The notice says "no specific action or written response is required" (Purpose, p.1; closing, p.4). It recommends review without imposing new requirements. Original September 10, 1991 communication. ^f5

## Views

- NRC warns one driver-card failure removes redundancy and two would eliminate automatic trip (p.1). This identifies a shared vulnerability, not an observed two-train Harris failure. ^v1

## Summary

Harris is a post-Salem example in which the reactor stopped successfully despite one breaker failing its automatic demand. The successful outcome must not conceal degraded redundancy, and the 22-second discovery clock must not be mislabeled reactor shutdown latency.

A shared output card defeated two otherwise diverse breaker actuators. The successful manual route and other train remained available. NRC traced the card's damage to maintenance and found the post-maintenance test exercised manual operation without testing the failed automatic path. Earlier recommendations offered procedural precautions or a fused card; Harris had relied on procedures, but the required functional test was missed after the later maintenance work.

This notice therefore records a dependency and a verification failure as well as a failed actuator demand. It alerts other plants but creates no new mandatory action.

## Key numbers

- Event June 3, 1991; 100% power; about 22 seconds to discovery of A breaker failure(p.1).

## Methods and limits

- Primary NRC account, underlying LER not read. No total-RPS failure or exact demand-to-subcriticality time.
