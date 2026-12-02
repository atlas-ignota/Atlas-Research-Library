---
type: source
kind: report
title: "Wind Turbine Supply Agreement — Madison Gas and Electric / Vestas-American, Top of Iowa Phase III, with SCADA Exhibit D.2.1"
author: ["Madison Gas and Electric Company","Vestas-American Wind Technology, Inc."]
issued: 2006-09-29
publisher: "SEC EDGAR — Exhibit 10.2 and SCADA exhibits"
link: "https://www.sec.gov/Archives/edgar/data/61339/000006133906000020/ex102.htm"
accessed: 2026-10-17
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial remote access and isolation boundaries"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Wind Turbine Supply Agreement — Madison Gas and Electric / Vestas-American, Top of Iowa Phase III, with SCADA Exhibit D.2.1

**Provenance.** Filed agreement cover and SCADA Exhibit D.2.1, including attached VestasOnline Business specifications, read directly. Exhibit URL: https://www.sec.gov/Archives/edgar/data/61339/000006133906000020/ex102d2.htm . These are parts of one contractual work, not separate sources. Found through contract searches.

**Who is behind it.** Buyer/OEM commercial agreement with vendor technical exhibits; authoritative for these agreed terms and described system, not contemporary fleetwide practice.

## Facts

- Exhibit D.2.1 §1.5 requires "unrestricted local and remote access" during service to meet availability covenants and support/upgrade the SCADA server. Vestas configures the VPN; buyer supplies the Internet line. Original contract, 2006-09-29. ^f1
- Attached software description §3.2.1 allows turbine stop, pause, start, reset and yaw commands; "Only users with appropriate access rights" may issue them, with an operator confirmation. Original specification attached to the 2006 agreement. ^f2
- Section 3.2.2 permits "up to 10 turbine groups" to be started, stopped or reset together or with a selected delay. Original specification attached to the agreement; this is a group limit, not ten turbines or ten plants. ^f3

## Views

- No independent security evaluation. The access requirement is justified by support and availability commitments. ^v1

## Summary

A concrete agreement links availability obligations to a retained vendor VPN path and supplies a control-capable SCADA interface. User rights and command confirmation are documented. A second-person customer approval for each vendor session is not.

## Key numbers

- Up to ten predefined turbine groups (f3); no verified current remote fleet size.

## Methods and limits

Historical Windows-era architecture; do not generalize it to current Vestas contracts. The exhibit supports server upgrades and operational commands, without enumerating turbine-firmware or protection-setting rights.
