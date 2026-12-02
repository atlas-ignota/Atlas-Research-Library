---
type: topic
title: "Autonomous-vehicle incident reporting and permit enforcement"
areas: ["AI security and control"]
updated: 2026-10-19
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Autonomous-vehicle incident reporting and permit enforcement

**Scope.** California and US AV testing/deployment reports, disclosure scope, enforcement and the evidentiary limits of Cruise case records. Neighbours: [[Testing-stage safety reporting and incident classification]], [[Incident report fields and coding reliability]] and [[AI incident reporting regimes and precedents]]. Federal NHTSA ADS and Level 2 reporting editions retain their different triggers and timing. [[Tempe Uber crash, human fallback and legal accountability]] hold the narrower source groups.

**Read this first.** This organizes library source notes. Their reading scope, edition, attribution and verification limits apply; this organizer did not reread the underlying publications or reproduce their results.

## Overview

- **California DMV's AVIM 2026-001A sets April 28, 2026 effectiveness, August 26 commencement of monthly reporting, and September 30 as the first quarterly submission deadline; these are separate implementation milestones in a changed AV regime.** [Autonomous Vehicle Industry Memo AVIM 2026–001A: AV Reporting Requirements f1](../sources/AI%20security%20and%20control/2026-10-17/California%20AV%20reporting%20requirements%20-%20April%202026%20regime%20transition.md)

- **DMV's October 24, 2023 Cruise deployment suspension cites unsafe operation and safety-information misrepresentation, finding the omission impeded timely safety evaluation; this is an original permit decision rather than a generic reporting proposal.** [Order of Suspension: Cruise LLC Autonomous Vehicles Deployment Permit f3](../sources/AI%20security%20and%20control/2026-10-17/California%20DMV%20Cruise%20deployment%20permit%20suspension%20-%20October%2024%202023.md)

- **The September 2024 Cruise consent order records omitted post-stop dragging in its 3 and 11 October 2023 written reports, first described in writing on 3 November; NHTSA had already received the full video on 3 October, before the one-day report.** [In re: Cruise, LLC, Standing General Order 2021-01 Reporting — Consent Order f1](../sources/AI%20security%20and%20control/2026-10-17/Cruise%20NHTSA%20consent%20order%20-%20Incomplete%20crash%20reports%20September%202024.md)

- **Koopman's updated audit identifies 39 uncrewed Cruise crashes in July-August 2023, with eight matched DMV filings and 31 unmatched; these are author matches across differently scoped regulator populations, not regulator findings of 31 violations.** [A Snapshot of Cruise Crash Reporting Transparency: July & August 2023 f1](../sources/AI%20security%20and%20control/2026-10-17/Cruise%20crash%20reporting%20transparency%20-%20Koopman%20July%20and%20August%202023%20audit.md)

## Facts

### Other jurisdictions, international and industry channels

- California DMV's AVIM 2026-001A sets April 28, 2026 effectiveness, August 26 commencement of monthly reporting, and September 30 as the first quarterly submission deadline; these are separate implementation milestones in a changed AV regime. [Autonomous Vehicle Industry Memo AVIM 2026–001A: AV Reporting Requirements f1](../sources/AI%20security%20and%20control/2026-10-17/California%20AV%20reporting%20requirements%20-%20April%202026%20regime%20transition.md)

- CPUC's final July 25, 2024 Cruise settlement decision orders $112,500, calculated at the stated $7,500 daily maximum for 15 days of incomplete disclosure, payable within 30 days; the order does not establish payment receipt. [Decision 24-07-004: Presiding Officer’s Decision Approving Offered Settlement Terms and Granting Deferral of the Order to Show Cause Proceedings f3](../sources/AI%20security%20and%20control/2026-10-17/California%20CPUC%20Cruise%20disclosure%20settlement%20-%20Decision%2024-07-004.md)

- DMV's October 24, 2023 Cruise deployment suspension cites unsafe operation and safety-information misrepresentation, finding the omission impeded timely safety evaluation; this is an original permit decision rather than a generic reporting proposal. [Order of Suspension: Cruise LLC Autonomous Vehicles Deployment Permit f3](../sources/AI%20security%20and%20control/2026-10-17/California%20DMV%20Cruise%20deployment%20permit%20suspension%20-%20October%2024%202023.md)

- The third amendment to NHTSA's crash-reporting order took effect on 16 June 2025 and uses five-calendar-day serious-event reporting. Tow-away remains an independent ADS trigger but no longer an independent Level 2 trigger; counts spanning editions therefore mix changing legal reporting populations. [NHTSA 2021 amended 2025 f4](../sources/AI%20security%20and%20control/2026-10-17/NHTSA%20Standing%20General%20Order%202021-01%20-%20Original%20and%20three%20amendments.md).

- Arizona's current AV statute distinguishes licensed-human-driver operation from driverless operation, which requires a law-enforcement interaction plan and compliance/fallback statement. Missing filings can trigger a cease-and-desist letter; a separate safety-restriction procedure requires notice and corrective certification. The 2021 enactment supplies legal processes, without establishing their exercise or adoption of every NTSB recommendation ([Arizona Legislature 2021/current provisions f2–f4](../sources/AI%20security%20and%20control/2026-10-19/Arizona%20autonomous%20vehicle%20law%20-%20HB2813%202021%20and%20current%20provisions.md)).
- NHTSA announced AV TEST on June 15, 2020 as a voluntary program, with nine companies and eight states initially participating; participants could choose to share testing-activity details. Its tracking tool launched September 2. Neither milestone imposed comprehensive crash reporting or mandatory agency evaluation of safety plans ([Owens/NHTSA 2020 f1–f3](../sources/AI%20security%20and%20control/2026-10-19/NHTSA%20AV%20TEST%20Initiative%20-%20Voluntary%20launch%20and%20online%20tool%202020.md)).

### Historical autonomous-vehicle testing reporting

- California's historical 2022 testing regulation required OL316 collision reports within 10 days for public-road testing or driverless-testing permit vehicles causing property damage, injury or death; it does not supply a current 2026 rule or a deployment-wide denominator. [California Code of Regulations, Title 13, Articles 3.7 and 3.8: Testing and Deployment of Autonomous Vehicles — Historical Editions f2](../sources/AI%20security%20and%20control/2026-10-17/California%20AV%20testing%20and%20deployment%20regulations%20-%20Historical%202022%20and%202021%20editions.md)

- California DMV's February 2, 2024 release says 18 permit holders reported no public-road testing and one unnamed company was being suspended for failing to file its annual report; later reinstatement is not established. [Autonomous Vehicle Permit Holders Report a Record 9 Million Test Miles in California in 12 Months f2](../sources/AI%20security%20and%20control/2026-10-17/California%20DMV%20annual%20disengagement%20reporting%20-%202023%20reporting%20year%20release.md)

- PennDOT's July 2018 authorization guidance asked for risk/fallback plans or a NHTSA voluntary self-assessment, normally required a second associate above a posted 25 mph unless enhanced single-driver training was reviewed, and specified crash notice within six hours. NTSB later called the authorization process voluntary and reported participation by all six active developers; these are historical scheme terms rather than today's law or a measured safety effect ([PennDOT 2018 f2–f3, f6–f7](../sources/AI%20security%20and%20control/2026-10-19/PennDOT%20Automated%20Vehicle%20Testing%20Guidance%20-%20July%202018.md)).
- SAE's public J3018 records show an original March 2015 edition predating Tempe, a September 2019 Information Report and a December 2020 Recommended Practice covering supervised prototype Levels 3–5 and in-vehicle fallback-driver training. The scope excludes remote/driverless fallback and production-system evaluation; the full standards were not read and their compulsory adoption or effects were not established ([SAE 2015–2020 f1–f4](../sources/AI%20security%20and%20control/2026-10-19/SAE%20J3018%20-%20On-road%20prototype%20ADS%20testing%20guidance%202019%20and%202020.md)).

### Independent detection and record comparisons

- Koopman's updated audit identifies 39 uncrewed Cruise crashes in July-August 2023, with eight matched DMV filings and 31 unmatched; these are author matches across differently scoped regulator populations, not regulator findings of 31 violations. [A Snapshot of Cruise Crash Reporting Transparency: July & August 2023 f1](../sources/AI%20security%20and%20control/2026-10-17/Cruise%20crash%20reporting%20transparency%20-%20Koopman%20July%20and%20August%202023%20audit.md)

- NHTSA's June 2022 ADS reporting summary states a prototype crash led to an ADS-software recall and an information request investigating remedy adequacy. The report does not name the example or quantify the mandate's effect on recurrence; notice, enforcement activity and validated correction remain separate outcomes. [NHTSA 2022 f4](../sources/AI%20security%20and%20control/2026-10-17/NHTSA%20ADS%20crash%20reporting%20summary%20-%20June%202022.md).

### What a report should contain

- The September 2024 Cruise consent order records omitted post-stop dragging in its 3 and 11 October 2023 written reports, first described in writing on 3 November; NHTSA had already received the full video on 3 October, before the one-day report. [In re: Cruise, LLC, Standing General Order 2021-01 Reporting — Consent Order f1](../sources/AI%20security%20and%20control/2026-10-17/Cruise%20NHTSA%20consent%20order%20-%20Incomplete%20crash%20reports%20September%202024.md)

### Incident-account corrections and scope disclosure

- Exponent's December 2023 Cruise root-cause report says Cruise retained it and excludes an overall review of safety culture or technology; this technical assessment should not be treated as a general safety finding. [Cruise AV SF Incident—Pedestrian Collision (Exponent Project 2310645.000): Technical Root Cause Analysis f1](../sources/AI%20security%20and%20control/2026-10-17/Exponent%20Cruise%20pedestrian%20collision%20technical%20root%20cause%20analysis%20-%20December%202023.md)

### Admitted reporting failures and enforceable remedies

- Cruise's admitted facts state that its October 3 and October 11, 2023 mandatory incident narratives omitted the pedestrian dragging, while the November 3 report disclosed it. The deferred prosecution record distinguishes successive written disclosures; it is an admission-backed reporting chronology, rather than a guilty verdict [United States v. Cruise 2024 f2](../sources/AI%20security%20and%20control/2026-10-17/United%20States%20v%20Cruise%20-%20Deferred%20prosecution%20agreement%20and%20admitted%20facts%202024.md).

## Views

### Incident-account corrections and scope disclosure

- Cruise's commissioned counsel review found no established intent to deceive but criticized incomplete explanation and reliance on video despite technical problems. The conclusion depends heavily on company evidence, and the review did not interview government regulators; later admitted federal facts require separate treatment. [Quinn Emanuel 2024 v1](../sources/AI%20security%20and%20control/2026-10-17/Quinn%20Emanuel%20review%20of%20Cruise%20October%202023%20disclosures%20-%20January%202024.md).

## Contradictions

## Key numbers

## Open questions

## Gaps

Differently scoped regulator records cannot establish a common violation denominator. Requests, orders, payment, restoration of permits and verified safety outcomes require separate evidence.

## Sources

- [Autonomous Vehicle Industry Memo AVIM 2026–001A: AV Reporting Requirements](../sources/AI%20security%20and%20control/2026-10-17/California%20AV%20reporting%20requirements%20-%20April%202026%20regime%20transition.md) · tier 1 · report · undated
- [California Code of Regulations, Title 13, Articles 3.7 and 3.8: Testing and Deployment of Autonomous Vehicles — Historical Editions](../sources/AI%20security%20and%20control/2026-10-17/California%20AV%20testing%20and%20deployment%20regulations%20-%20Historical%202022%20and%202021%20editions.md) · tier 1 · standard · undated
- [Decision 24-07-004: Presiding Officer’s Decision Approving Offered Settlement Terms and Granting Deferral of the Order to Show Cause Proceedings](../sources/AI%20security%20and%20control/2026-10-17/California%20CPUC%20Cruise%20disclosure%20settlement%20-%20Decision%2024-07-004.md) · tier 1 · standard · 2024
- [In re: Cruise, LLC, Standing General Order 2021-01 Reporting — Consent Order](../sources/AI%20security%20and%20control/2026-10-17/Cruise%20NHTSA%20consent%20order%20-%20Incomplete%20crash%20reports%20September%202024.md) · tier 1 · standard · 2024
- [Order of Suspension: Cruise LLC Autonomous Vehicles Deployment Permit](../sources/AI%20security%20and%20control/2026-10-17/California%20DMV%20Cruise%20deployment%20permit%20suspension%20-%20October%2024%202023.md) · tier 1 · standard · 2023
- [Standing General Order 2021-01: Incident Reporting for Automated Driving Systems (ADS) and Level 2 Advanced Driver Assistance Systems (ADAS)](../sources/AI%20security%20and%20control/2026-10-17/NHTSA%20Standing%20General%20Order%202021-01%20-%20Original%20and%20three%20amendments.md) · tier 1 · standard · 2021
- [Summary Report: Standing General Order on Crash Reporting for Automated Driving Systems](../sources/AI%20security%20and%20control/2026-10-17/NHTSA%20ADS%20crash%20reporting%20summary%20-%20June%202022.md) · tier 1 · report · 2022
- [United States v. Cruise, LLC: Deferred Prosecution Agreement, Statement of Facts and Safety Compliance Program](../sources/AI%20security%20and%20control/2026-10-17/United%20States%20v%20Cruise%20-%20Deferred%20prosecution%20agreement%20and%20admitted%20facts%202024.md) · tier 1 · standard · 2024
- [Automated Vehicle Testing Guidance](../sources/AI%20security%20and%20control/2026-10-19/PennDOT%20Automated%20Vehicle%20Testing%20Guidance%20-%20July%202018.md) · tier 1 · standard · 2018
- [A Snapshot of Cruise Crash Reporting Transparency: July & August 2023](../sources/AI%20security%20and%20control/2026-10-17/Cruise%20crash%20reporting%20transparency%20-%20Koopman%20July%20and%20August%202023%20audit.md) · tier 2 · post · 2023
- [Cruise AV SF Incident—Pedestrian Collision (Exponent Project 2310645.000): Technical Root Cause Analysis](../sources/AI%20security%20and%20control/2026-10-17/Exponent%20Cruise%20pedestrian%20collision%20technical%20root%20cause%20analysis%20-%20December%202023.md) · tier 2 · report · 2023
- [Report to the Boards of Directors of Cruise LLC, GM Cruise Holdings LLC, and General Motors Holdings LLC Regarding the October 2, 2023 Accident in San Francisco](../sources/AI%20security%20and%20control/2026-10-17/Quinn%20Emanuel%20review%20of%20Cruise%20October%202023%20disclosures%20-%20January%202024.md) · tier 2 · report · 2024
- [Autonomous Vehicle Permit Holders Report a Record 9 Million Test Miles in California in 12 Months](../sources/AI%20security%20and%20control/2026-10-17/California%20DMV%20annual%20disengagement%20reporting%20-%202023%20reporting%20year%20release.md) · tier 3 · article · 2024
- [Arizona HB 2813, Chapter 117 (2021): autonomous vehicles, with current A.R.S. 28-9702 and 28-9708](../sources/AI%20security%20and%20control/2026-10-19/Arizona%20autonomous%20vehicle%20law%20-%20HB2813%202021%20and%20current%20provisions.md) · tier 2 · legislation · 2021
- [AV TEST Initiative Launch Remarks](../sources/AI%20security%20and%20control/2026-10-19/NHTSA%20AV%20TEST%20Initiative%20-%20Voluntary%20launch%20and%20online%20tool%202020.md) · tier 3 · webpage · 2020
- [Safety-Relevant Guidance for On-Road Testing of Prototype Automated Driving System (ADS)-Operated Vehicles](../sources/AI%20security%20and%20control/2026-10-19/SAE%20J3018%20-%20On-road%20prototype%20ADS%20testing%20guidance%202019%20and%202020.md) · tier 2 · standard · 2020
