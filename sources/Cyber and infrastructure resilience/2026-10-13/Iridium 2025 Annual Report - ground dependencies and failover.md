---
type: source
kind: report
title: "Iridium Communications Inc. 2025 Annual Report"
author: ["Iridium Communications Inc."]
issued: 2026
publisher: "Iridium Communications Inc."
link: "https://www.iridium.com/sites/default/files/2026-04/Iridium_Communications_Inc_2025_Annual_Report.pdf"
accessed: 2026-10-13
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Emergency communications during prolonged outages"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Iridium Communications Inc. 2025 Annual Report

**Provenance.** Read network architecture, ground-operation risks and handset specifications in the official annual-report PDF; embedded 10-K signed February 12, 2026. Same work's [SEC 10-K](https://www.sec.gov/Archives/edgar/data/1418819/000141881926000009/irdm-20251231.htm). The annual-report wrapper's issue date is not established beyond 2026.

**Who is behind it.** Operator's investor disclosure: firsthand architecture and stated risk assumptions, alongside commercial advocacy. Financial auditing does not independently validate resilience claims.

## Facts
- Its 66 operational satellites crosslink with up to four peers, removing need for "local ground infrastructure" (printed p.20). Traffic still grounds through teleports and gateways; commercial calls/data use Tempe and constellation control uses Leesburg (pp.20–21). As of the February 2026 filing; original operator disclosure. ^f1
- The US government has its own gateway; Russia's commercial gateway serves Russian traffic only: "primary commercial gateway" is Tempe (p.21). As of filing; original architecture disclosure. ^f2
- Iridium estimates a Tempe disruption could require "up to several hours" to move most services to backup, longer for some; a further failure during backup could cause extended loss (p.27). As of filing; original contingency estimate, not observed recovery time. ^f3
- The report advertises the 9555's maximum as "3.1 hours of talk time" (p.17). As of filing; manufacturer specification, not measured blackout endurance. ^f4

## Views
- Iridium argues crosslinks reduce single-point exposure relative to bent-pipe systems, while explicitly warning that ground power, software, cyber or physical failures may interrupt service (pp.20,27). Operator assessment; no numerical survivability confidence. ^v1

## Summary
Iridium supplies a clear separation between regional independence and ground-network independence. Satellite routing can reach ground facilities away from the user's region; those facilities still process service and manage the network. Backup transition is an estimate, not a continuity guarantee.

Library inference: specify the service in a cold-start comparison. Retail commercial voice, short-burst messages, a managed talk group and government gateway access should not be treated as interchangeable products. Establish which is actually provisioned for the proposed custodians, then map its terrestrial termination and operational support.

Crosslinks provide a reason to expect better geographical flexibility; they do not supply a reason to assume that authenticated calls continue after every gateway or control facility loses support. A national scenario should explicitly locate surviving grounds, their independent electricity and the routes that connect them to the destination. A shutdown scenario additionally needs an account of who can keep the service authorized and operating.

Handset autonomy belongs in the same analysis. Talk-time specifications are a short-term battery metric and say little about a scheduled low-duty-cycle plan, aged spares or charging during poor weather. Measure energy use under the proposed operating schedule rather than multiplying a marketing runtime into a week.

The missing empirical test is prolonged service delivery after controlled ground-facility impairment. This disclosure identifies what to investigate but does not complete that test.

## Key numbers
- 66 operational satellites and up to four crosslinks per satellite (p.20, ^f1).
- Several-hour expected backup transition for most services; some longer (p.27, ^f3).
- 9555: up to 3.1 hours talk (p.17, ^f4).

## Methods and limits
Selected technical/risk sections of a 115-page annual report; no observed nationwide outage, failover trial or gateway fuel-duration data.
