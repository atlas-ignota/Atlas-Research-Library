---
type: topic
title: "Air traffic service outages and contingency readiness"
areas: ["Cyber and infrastructure resilience"]
updated: 2026-10-19
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Air traffic service outages and contingency readiness

**Scope.** Air-traffic information, flight-plan processing and radar/radio service failures; technical recovery, contingency processes, downstream capacity and oversight. [[Service restoration and backup readiness after infrastructure failures]] covers broader recovery; [[Safety investigation recommendations and verified follow-through]] covers recommendation status; [[Emergency communications during prolonged outages]] covers other emergency users.

**Read this first.** This topic organizes library source notes; the original documents were not reread in this organizer run. Outage onset, restrictions, technical release, full passenger recovery and accepted corrective assurance have separate clocks. Operator accounts and administrative closure do not provide independent throughput or fault-injection results.

## Overview

- **NOTAM failure combined pre-existing synchronization trouble with unauthorized maintenance.** Later FAA written answers refine the simpler initial deletion account [hearing f2–f8](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FAA%20NOTAM%20system%20failure%20hearing%20-%20February%202023%20with%20written%20answers.md) [FAA retrospective f1–f8](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/NOTAM%20January%202023%20outage%20and%20subsequent%20improvements%20-%20FAA%20ICAO%20paper.md).
- **Contingency activation has decision, human-entry and reconciliation constraints.** FAA's candidate-NOTAM FAQ promises readiness within an hour after activation decision, rather than after outage onset [contingency FAQ f1–f5](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Candidate%20NOTAM%20Contingency%20System%20-%20FAA%20frequently%20asked%20questions.md).
- **NATS recommendation closure combines completed and continuing work.** CAA's December 2025 report and June 2026 addendum must retain their status definitions and a chronological inconsistency [CAA status f1–f7](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/NATS%20review%20recommendations%20-%20CAA%20status%20report%20CAP3193.md) [CAA addendum f1–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/NATS%20review%20recommendations%20-%20CAA%20final%20closure%20addendum%20June%202026.md).
- **Newark technical repairs coexist with staffing-based scheduling limits.** July 2025 fiber commissioning and a future October 2026 order have different endpoints [FAA fiber f1–f6](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Newark%20communications%20network%20-%20FAA%20fiber%20transition%20July%202025.md) [FAA order f1–f7](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Newark%20operating%20limitations%20-%20FAA%20orders%20and%20June%202026%20extension.md).

## Facts

### NOTAM onset, safe release and revised mechanism

- FAA's operational advisory fixes failure of new/amended NOTAM processing at January 10, 2023 20:28 UTC; its advisory end window is not restoration [ATCSCC f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/NOTAM%20outage%20onset%20-%20FAA%20ATCSCC%20advisory%20006%20January%202023.md).
- FAA's ICAO paper describes the next morning's 07:15 EST commercial-departure stop and a 09:07 rebuild/testing/release endpoint, with later airport congestion. Its source note preserves a conflicting contemporary 08:50 lifted-stop statement [FAA retrospective f1–f8 and methods](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/NOTAM%20January%202023%20outage%20and%20subsequent%20improvements%20-%20FAA%20ICAO%20paper.md).
- FAA's later Senate written answers say synchronization trouble predated deletion; unauthorized maintenance removed the operating database's only file set. Reported changes include federal oversight, delayed replication and backup access, without public test results [Senate record f2–f8](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FAA%20NOTAM%20system%20failure%20hearing%20-%20February%202023%20with%20written%20answers.md).
- The candidate-NOTAM FAQ specifies trained/authorized human entry, activation within an hour of a decision, a four-hour intended operating period and manual transfer back to primary service. These are design assumptions, not observed capacity [FAQ f1–f5](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Candidate%20NOTAM%20Contingency%20System%20-%20FAA%20frequently%20asked%20questions.md).

### NATS failure, repair and assurance

- NATS's final report corrects its software history: a protective 2018 test disappeared in a 2021 rewrite. It separates immediate filtering, September 18–19, 2023 patching and a 26-minute password-verification recovery delay. Passenger backlog lasted beyond removal of traffic regulations [NATS f1–f7](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/NATS%20Major%20Incident%20Investigation%20Final%20Report%20-%20August%202023%20failure.md).
- CAA's December 2025 report records 32 of 34 recommendations closed or integrated, explicitly including future continuing outputs; R1/R8 remained open, and a February 2025 exercise had no published performance data [CAA status f1–f7](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/NATS%20review%20recommendations%20-%20CAA%20status%20report%20CAP3193.md).
- CAA's June 2026 addendum closes R1/R8 on further evidence and says all recommendations are completed or integrated. Its reference to May 2025 conflicts with the December-2025 open-item chronology; no corrected completion date or measured fallback capacity is supplied [CAA addendum f1–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/NATS%20review%20recommendations%20-%20CAA%20final%20closure%20addendum%20June%202026.md).

### Newark failure, infrastructure and capacity

- FAA's dated statements describe separate April 28, May 9, May 11 and May 19, 2025 events, including a roughly 90-second May 9 radar/radio loss and two-second May 19 radio loss. Staffing and construction also contributed to continuing limits [FAA statements f1–f9](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Newark%20radar%20and%20radio%20outages%20-%20FAA%20statements%20April%20to%20September%202025.md).
- OIG's July 2025 initiation memo describes primary/redundant communication failures and plans an August audit of the July 2024 responsibility transfer. It is an audit announcement, not completed findings [OIG f1–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Newark%20TRACON%20relocation%20-%20DOT%20OIG%20audit%20announcement%20July%202025.md).
- FAA reports commissioning two-path fiber communications on July 3, 2025 after June installation/testing and a deployed temporary satellite backup. A local STARS hub remains prospective, and path independence and failover throughput are not demonstrated [FAA completion f1–f6](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Newark%20communications%20network%20-%20FAA%20fiber%20transition%20July%202025.md).
- The June 2026 order publishes a future October 25, 2026–October 30, 2027 limit of 36 arrivals plus 36 departures hourly. It cites 74 certified controllers against target 114 at Philadelphia TRACON and 28 against 46 in Area C; these are staffing-based limits rather than measured outage fallback [FAA order f1–f7](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Newark%20operating%20limitations%20-%20FAA%20orders%20and%20June%202026%20extension.md).

## Views

- FAA recommends separate public-update and coordination channels after an overwhelmed NOTAM hotline [FAA retrospective v1–v2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/NOTAM%20January%202023%20outage%20and%20subsequent%20improvements%20-%20FAA%20ICAO%20paper.md).
- NATS calls its patch permanent for the specific defect; its own investigation and CAA closure records do not disclose independent code reproduction or realistic fallback throughput [NATS v1–v2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/NATS%20Major%20Incident%20Investigation%20Final%20Report%20-%20August%202023%20failure.md) [CAA v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/NATS%20review%20recommendations%20-%20CAA%20final%20closure%20addendum%20June%202026.md).

## Contradictions

Retain FAA's 08:50 versus later 09:07 ground-stop release accounts and CAA's inconsistent completion chronology. The NOTAM maintenance/synchronization story was technically refined rather than establishing that fully functional backups merely copied a deletion [FAA retrospective methods](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/NOTAM%20January%202023%20outage%20and%20subsequent%20improvements%20-%20FAA%20ICAO%20paper.md) [Senate f2–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FAA%20NOTAM%20system%20failure%20hearing%20-%20February%202023%20with%20written%20answers.md) [CAA f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/NATS%20review%20recommendations%20-%20CAA%20final%20closure%20addendum%20June%202026.md).

## Key numbers

- Candidate-NOTAM activation: one hour after the decision, separate from its four-hour intended duration and eight-hour condition horizon [FAQ f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Candidate%20NOTAM%20Contingency%20System%20-%20FAA%20frequently%20asked%20questions.md).
- Newark: 72 total scheduled hourly operations in the future extension, not 72 arrivals plus departures separately [FAA order f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Newark%20operating%20limitations%20-%20FAA%20orders%20and%20June%202026%20extension.md).

## Open questions

## Gaps

Underlying MITRE and OIG audit results, NATS contingency-capacity evidence, accepted STARS-hub commissioning, measured manual processing and independent repeated-failure tests remain missing.

## Sources

- [The Federal Aviation Administration’s NOTAM System Failure and Its Impacts on a Resilient National Airspace](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FAA%20NOTAM%20system%20failure%20hearing%20-%20February%202023%20with%20written%20answers.md) · tier 1 · report · 2024
- [NOTAM System in the US: January 11, 2023, Outage and Subsequent Improvements](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/NOTAM%20January%202023%20outage%20and%20subsequent%20improvements%20-%20FAA%20ICAO%20paper.md) · tier 1 · report · 2023

- [Frequently Asked Questions Regarding the Candidate NOTAM Contingency System](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Candidate%20NOTAM%20Contingency%20System%20-%20FAA%20frequently%20asked%20questions.md) · tier 2 · report
- [NATS Major Incident Investigation Final Report: Flight Plan Reception Suite Automated (FPRSA-R) Sub-system Incident 28th August 2023](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/NATS%20Major%20Incident%20Investigation%20Final%20Report%20-%20August%202023%20failure.md) · tier 2 · report · 2024
- [Addendum: Final Status Update on CAP3193 Recommendations](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/NATS%20review%20recommendations%20-%20CAA%20final%20closure%20addendum%20June%202026.md) · tier 3 · report · 2026
- [Recommendations from the Independent Review of NERL’s August 2023 Flight Planning System Failure: Status report](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/NATS%20review%20recommendations%20-%20CAA%20status%20report%20CAP3193.md) · tier 2 · report · 2026
- [Secretary Duffy Announces Completion of Another Major Milestone for Operations at Newark Liberty Airport](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Newark%20communications%20network%20-%20FAA%20fiber%20transition%20July%202025.md) · tier 2 · webpage · 2025
- [Operating Limitations at Newark Liberty International Airport — Extension to Order, June 2026](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Newark%20operating%20limitations%20-%20FAA%20orders%20and%20June%202026%20extension.md) · tier 2 · legislation · 2026
- [FAA Statements on Newark Liberty International Airport](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Newark%20radar%20and%20radio%20outages%20-%20FAA%20statements%20April%20to%20September%202025.md) · tier 2 · webpage · 2025
- [Audit Announcement: FAA’s Relocation of Newark-Area Terminal Radar Approach Control (TRACON) Responsibilities](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Newark%20TRACON%20relocation%20-%20DOT%20OIG%20audit%20announcement%20July%202025.md) · tier 3 · report · 2025
- [ATCSCC ADVZY 006 DCC 01/11/2023 NOTAM SYSTEM EQUIPMENT OUTAGE_FYI](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/NOTAM%20outage%20onset%20-%20FAA%20ATCSCC%20advisory%20006%20January%202023.md) · tier 3 · webpage · 2023