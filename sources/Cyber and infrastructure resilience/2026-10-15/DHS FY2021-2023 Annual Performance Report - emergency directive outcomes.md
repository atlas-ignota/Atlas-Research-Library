---
type: source
kind: report
title: "Annual Performance Report, Fiscal Years 2021–2023"
author: ["United States Department of Homeland Security"]
issued: 2022-04-19
publisher: "DHS"
link: "https://www.dhs.gov/sites/default/files/2022-04/DHS%20FY21-23%20APR.pdf"
accessed: 2026-10-15
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Federal cyber directives and verified remediation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Annual Performance Report, Fiscal Years 2021–2023

**Provenance.** DHS performance report, found by searching for CISA's 100% Exchange and SolarWinds disconnection claims. Read the publication information and cybersecurity-directives section, printed pp. 160–161, with surrounding CISA programme context. The first extracted cover incorrectly says FY 2020–2022; the About this Report section, running headers and substantive contents identify FY 2021–2023. Publication date is stated in About this Report. Full text: DHS FY2021-2023 Annual Performance Report - emergency directive outcomes - Full text.

**Who is behind it.** DHS reports the performance of its component CISA. These are administrative performance statements based on reported instances, rather than an independent compromise-assessment audit. The report does not publish the underlying emergency-directive inventories.

## Facts
- For SolarWinds, DHS reports "99 percent of reported affected instances" confirmed disconnected as of August 2021 (printed p. 161, ED 21-01 paragraph). Original DHS/CISA aggregate; the number of instances and discovery completeness are not disclosed. ^f1
- For Exchange, DHS says "100 percent of reported on-premises Exchange instances" had been updated or disconnected as of August 2021 (p. 161, ED 21-02 paragraph). Original administrative aggregate; patching and disconnection are combined, with no absolute device count or separate totals. ^f2
- In that same Exchange paragraph, "84 percent of agencies" hosting on-premises Exchange had reported their status on hardening requirements (p. 161). As of August 2021; original DHS/CISA aggregate. This is a reporting rate, not an 84% completed-hardening rate; the agency denominator is absent. ^f3
- DHS describes four FY2021 directives as supporting security of "over 2.3 million hosts" (p. 160). As of FY2021; original programme-level statement across EDs 21-01 through 21-04. This is not a count of SolarWinds/Exchange devices disconnected, rebuilt or replaced. ^f4

## Views
- DHS attributes rapid emergency response partly to industry collaboration and agency effort (pp. 160–161). This is a qualitative programme assessment without a comparison group or estimated independent effect of the legal order. ^v1

## Summary
The report contains the most useful fleet percentages found in this run. Its August 2021 status shows nearly all reported affected SolarWinds instances disconnected and all reported Exchange instances either updated or disconnected. It supplies neither underlying inventory totals nor the split between the two Exchange remedies. Those omissions prevent an honest answer in numbers of physical devices, installations or completed rebuilds.

The hardening statistic is easy to misread. DHS says 84% of agencies hosting on-premises Exchange reported their status regarding hardening requirements. It does not say those agencies had completed hardening, or that the remaining 16% had failed to harden. Because the directive's hardening deadline was June 28, the August reporting figure reveals an incomplete public accounting after the deadline, without quantifying actual late remediation.

The SolarWinds figure also needs to remain distinct from CISA's earlier statement that all reporting affected agencies had disconnected within 72 hours. One metric counts agencies early in the event, the other reported instances eight months later. The available material does not explain the difference, and it would be unwarranted to infer either later reconnection or a precise missed-device count.

The larger 2.3-million-host claim describes the reach of four directives, including Pulse Connect Secure and Windows Print Spooler. Importing it as the number of compromised hosts removed would greatly overstate the evidence. Overall, the report establishes broad administrative remediation coverage, with substantially less information about containment dates, residual access, or independently verified recovery.

## Key numbers
- August 2021: SolarWinds 99% of reported affected instances disconnected (p. 161; f1).
- August 2021: Exchange 100% of reported instances updated or disconnected; 84% of hosting agencies reported hardening status (p. 161; f2–f3).
- Four directives supported security of over 2.3 million hosts, a separate population (p. 160; f4).

## Methods and limits
Departmental annual performance reporting; no published denominator, device-level records, inventory omission test, remediation-date distribution, independent validation results or residual-compromise count in this section. Percentages cannot be converted into absolute agency/device counts. See [[Cybersecurity Federal Response to SolarWinds and Microsoft Exchange Incidents]] for GAO's separate 23-agency reporting cohort.
