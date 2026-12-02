---
type: topic
title: "BGP routing security and RPKI deployment"
areas: ["Cyber and infrastructure resilience"]
updated: 2026-10-19
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# BGP routing security and RPKI deployment

**Scope.** BGP incident histories, ROA coverage versus enforced route-origin validation, measurement denominators, origin-forgery limits and proposed US measures. Neighbors: [[Internet shutdown execution and residual connectivity]], [[Cloud control-plane failures and recovery validation]] and [[Shared infrastructure suppliers and fallback capacity]].

**Read this first.** This organization uses source notes. Route authorization, a path's rejection of invalid announcements and an AS's own filter deployment are different endpoints. Incident announcement windows do not imply universal outage throughout the interval.

## Overview

- **ROA coverage does not establish rejection of invalid routes.** NIST does not measure operational ROV, while APNIC measures user-path protection that can be inherited upstream ([NIST f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/NIST%20RPKI%20Monitor%20-%20methodology%20and%20measurement%20limits.md); [Huston f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/APNIC%20-%20How%20we%20measure%20RPKI%20ROA%20signing%20and%20route%20origin%20validation.md)).
- **Contemporary percentages depend on unit and sample.** APNIC's October 2026 dashboard is a seven-day average of measured user protection; RoVista and TORCH have different AS populations and indirect protection paths ([APNIC f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/APNIC%20I-RoV%20filtering%20metrics%20-%20world%20snapshot%20October%202026.md); [RoVista f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/RoVista%20-%20measuring%20route%20origin%20validation%20in%20RPKI.md); [TORCH f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/TORCH%20-%20IPv6%20invalid%20route%20filtering%20and%20ROV%20protection.md)).
- **Origin validation can accept a forged authorized origin.** Kentik's Celer reconstruction identifies use of Amazon's origin AS to make a targeted prefix RPKI-valid ([Madory f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Celer%20Bridge%20BGP%20hijack%202022%20-%20Kentik%20analysis%20and%20RPKI-valid%20forged%20origin.md)).
- **FCC reporting remained a proposal in the retained August 2026 agenda record.** Long-Term Actions and an undetermined next action do not establish final adoption or withdrawal ([FCC agenda f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FCC%202026%20regulatory%20agenda%20-%20BGP%20reporting%20remains%20a%20long-term%20action.md)).

## Facts

### Measurement objects and inherited protection

- Huston describes APNIC's user-centric path tests: an upstream filter can protect a user without the user's own AS configuring ROV ([Huston f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/APNIC%20-%20How%20we%20measure%20RPKI%20ROA%20signing%20and%20route%20origin%20validation.md)).
- APNIC's October 18, 2026 world endpoint is 30.44% measured I-ROV filtering protection under a seven-day average, rather than AS adoption or a raw daily rate ([APNIC f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/APNIC%20I-RoV%20filtering%20metrics%20-%20world%20snapshot%20October%202026.md)).
- Hermoso reports February 2026 IPv4 routes as 60.3% valid, 37.7% not found and 2.0% invalid; the separate 26.6% filtering result measures vantage-point protection ([Hermoso f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/APNIC%20routing%20security%20in%20APAC%20-%20February%202026%20ROA%20and%20ROV%20measurements.md)).
- MANRS reuses APNIC for user filtering protection and separately scores RPKI as valid fraction minus ten times invalid fraction; these indicators do not independently audit local filters ([MANRS f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/MANRS%20Observatory%20-%20data%20sources%20and%20RPKI%20score%20definitions.md)).
- NIST's six-hour snapshots concern unique prefix-origin pairs and separate address-space denominators; it explicitly does not measure operational ROV ([NIST f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/NIST%20RPKI%20Monitor%20-%20methodology%20and%20measurement%20limits.md)).
- RoVista reports perfect protection for 3,482 ASes, 12.3% of over 28,000 measured during December 2021–September 2023; upstream providers may cause high scores ([Li et al. f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/RoVista%20-%20measuring%20route%20origin%20validation%20in%20RPKI.md)).
- TORCH retains 1,685 ASes from its December 2025 IPv6 campaign: 26.9% score above 0.9 and 30.4% below 0.5. Tunnel selection and upstream protection preclude a global local-adoption interpretation ([Tian et al. f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/TORCH%20-%20IPv6%20invalid%20route%20filtering%20and%20ROV%20protection.md)).

### Incidents and endpoint boundaries

- Cloudflare's April 2018 account observes five Route53 /24s originated by AS10297 and servers answering only myetherwallet.com queries, with an approximate 11:05–12:55 UTC window and no global traffic denominator ([Poinsignon f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/BGP%20leaks%20and%20cryptocurrencies%20-%20Route53%20and%20MyEtherWallet%20hijack%202018.md)).
- Kentik observes Celer attack announcements/withdrawals between 19:39 and 22:07 UTC August 17, 2022. A forged Amazon AS14618 origin makes the targeted /24 RPKI-valid, illustrating the origin-only limitation ([Madory f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Celer%20Bridge%20BGP%20hijack%202022%20-%20Kentik%20analysis%20and%20RPKI-valid%20forged%20origin.md)).
- Cloudflare reports about 15% of its own global traffic lost at the worst point of the June 2019 leak and resolving export with DQE; neither is an Internet-wide event-average loss estimate ([Strickx f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Verizon%20BGP%20optimizer%20route%20leak%202019%20-%20Cloudflare%20impact%20account.md)).
- Cloudflare's detailed reconstruction dates leaked IPv4 routes to 10:34:25–12:38:54 UTC June 24, 2019, while IPv6 remains stable. The 2h4m29s interval concerns those leaked routes ([Levy f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Verizon%20BGP%20optimizer%20route%20leak%202019%20-%20technical%20reconstruction.md)).
- RIPE observes Pakistan's YouTube /24 announcement at 18:47 and PCCW withdrawal at 21:01 UTC February 24, 2008. The 134-minute announcement episode is not a uniform-outage or affected-site count ([RIPE f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/YouTube%20hijacking%20-%20RIPE%20NCC%20RIS%20case%20study%202008.md)).

### Proposed public measures

- FCC's June 2024 NPRM proposes annual plan updates, initial filings for Tier 1/other significant providers and separate quarterly public data for the largest group; these are proposed duties ([FCC NPRM f1, f3–f5](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/BGP%20risk%20mitigation%20progress%20-%20FCC%2024-62%20proposed%20reporting%20rules.md)).
- FCC's August 2026 agenda retains reporting under Long-Term Actions, with next action undetermined and the abstract still describing an NPRM ([FCC agenda f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FCC%202026%20regulatory%20agenda%20-%20BGP%20reporting%20remains%20a%20long-term%20action.md)).

## Views

- ONCD recommends inventories/ROAs, provider ROV and purchasing/grant incentives; its roadmap alone creates no binding procurement clause or grant condition ([ONCD v1–v2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Roadmap%20to%20enhancing%20internet%20routing%20security%20-%20ONCD%202024.md)).

## Contradictions

ROA validity, protected users, tested ASes and locally enforced filters are different measures. The reported percentages should not be pooled into a single adoption trend ([NIST f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/NIST%20RPKI%20Monitor%20-%20methodology%20and%20measurement%20limits.md); [APNIC f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/APNIC%20I-RoV%20filtering%20metrics%20-%20world%20snapshot%20October%202026.md); [TORCH f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/TORCH%20-%20IPv6%20invalid%20route%20filtering%20and%20ROV%20protection.md)).

## Key numbers

- APNIC October 18, 2026: 30.44% user-path filtering protection, seven-day average ([APNIC f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/APNIC%20I-RoV%20filtering%20metrics%20-%20world%20snapshot%20October%202026.md)).
- Cloudflare June 2019: about 15% of its own traffic at the worst point; leak window 2h4m29s ([Strickx f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Verizon%20BGP%20optimizer%20route%20leak%202019%20-%20Cloudflare%20impact%20account.md); [Levy f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Verizon%20BGP%20optimizer%20route%20leak%202019%20-%20technical%20reconstruction.md)).

## Open questions

Neighboring shutdown and cloud-recovery topics retain the wider infrastructure questions; no new shared Q-note is created.

## Gaps

Contemporary independently attributed local-filter/traffic coverage, deployment of path validation and a final FCC order are not established.

## Sources
- [Reporting on Border Gateway Protocol Risk Mitigation Progress; Secure Internet Routing — Notice of Proposed Rulemaking](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/BGP%20risk%20mitigation%20progress%20-%20FCC%2024-62%20proposed%20reporting%20rules.md) · tier 1 · report · 2024
- [NIST RPKI Monitor 2.0: Methodology and User's Guide](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/NIST%20RPKI%20Monitor%20-%20methodology%20and%20measurement%20limits.md) · tier 1 · webpage
- [Roadmap to Enhancing Internet Routing Security](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Roadmap%20to%20enhancing%20internet%20routing%20security%20-%20ONCD%202024.md) · tier 1 · report · 2024
- [YouTube Hijacking: A RIPE NCC RIS case study](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/YouTube%20hijacking%20-%20RIPE%20NCC%20RIS%20case%20study%202008.md) · tier 1 · report · 2008

- [How we measure: RPKI ROA signing and Route Origination Validation](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/APNIC%20-%20How%20we%20measure%20RPKI%20ROA%20signing%20and%20route%20origin%20validation.md) · tier 2 · post · 2023
- [I-RoV Filtering Metrics: Use of RPKI Validation for World (XA)](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/APNIC%20I-RoV%20filtering%20metrics%20-%20world%20snapshot%20October%202026.md) · tier 3 · dataset
- [Routing security in APAC: Trends from the APNIC region](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/APNIC%20routing%20security%20in%20APAC%20-%20February%202026%20ROA%20and%20ROV%20measurements.md) · tier 2 · post · 2026
- [BGP leaks and cryptocurrencies](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/BGP%20leaks%20and%20cryptocurrencies%20-%20Route53%20and%20MyEtherWallet%20hijack%202018.md) · tier 2 · post · 2018
- [What can be learned from recent BGP hijacks targeting cryptocurrency services?](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Celer%20Bridge%20BGP%20hijack%202022%20-%20Kentik%20analysis%20and%20RPKI-valid%20forged%20origin.md) · tier 2 · post · 2022
- [Unified Agenda of Federal Regulatory and Deregulatory Actions—2026: Reporting on Border Gateway Protocol Risk Mitigation Progress (RIN 3060-AL83)](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/FCC%202026%20regulatory%20agenda%20-%20BGP%20reporting%20remains%20a%20long-term%20action.md) · tier 2 · report · 2026
- [MANRS Observatory Data Sources](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/MANRS%20Observatory%20-%20data%20sources%20and%20RPKI%20score%20definitions.md) · tier 2 · webpage
- [RoVista: Measuring and Analyzing the Route Origin Validation (ROV) in RPKI](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/RoVista%20-%20measuring%20route%20origin%20validation%20in%20RPKI.md) · tier 2 · paper · 2023
- [TORCH: Characterizing Invalid Route Filtering via Tunnelled Observation](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/TORCH%20-%20IPv6%20invalid%20route%20filtering%20and%20ROV%20protection.md) · tier 2 · paper · 2026
- [How Verizon and a BGP Optimizer Knocked Large Parts of the Internet Offline Today](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Verizon%20BGP%20optimizer%20route%20leak%202019%20-%20Cloudflare%20impact%20account.md) · tier 2 · post · 2019
- [The deep-dive into how Verizon and a BGP Optimizer Knocked Large Parts of the Internet Offline Monday](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Verizon%20BGP%20optimizer%20route%20leak%202019%20-%20technical%20reconstruction.md) · tier 2 · post · 2019
