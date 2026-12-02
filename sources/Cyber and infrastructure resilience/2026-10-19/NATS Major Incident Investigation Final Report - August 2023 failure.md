---
type: "source"
kind: "report"
title: "NATS Major Incident Investigation Final Report: Flight Plan Reception Suite Automated (FPRSA-R) Sub-system Incident 28th August 2023"
author: ["NATS"]
issued: "2024-11-14"
publisher: "NATS; published by UK Civil Aviation Authority"
link: "https://www.caa.co.uk/publication/download/23340"
report-number: "CAP2993C; SAF013"
accessed: "2026-10-19"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Air traffic service outages and contingency readiness"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# NATS Major Incident Investigation Final Report: Flight Plan Reception Suite Automated (FPRSA-R) Sub-system Incident 28th August 2023

**Provenance.** Operator investigation led by Guy Allison, published alongside the independent CAA panel report. Read the introduction, executive summary, recovery and rectification sections, the incorporated September 2023 preliminary report's impact account, and July 2024 corrective Appendix 4. Publication date is the CAA catalogue date; the investigation includes material from earlier dates.

**Who is behind it.** NATS commissioned and investigated its own failure under its SAF013 process. Allison describes a just-culture investigation focused on learning, with safety as the overriding duty. This gives access to technical staff and records, but creates an institutional interest in defending system design and response. Appendix 4 acknowledges that the initial explanation of software history was incomplete; compare the independent panel's more demanding assurance recommendations.

## Facts

- The initially diagnosed missing exit-search logic was not the complete software history: retesting the original 2018 build found it could handle the problem flight plan while continuing automatic processing, because it had a separate protective logic test. That test was absent after a 2021 rewrite: "The logic test referred to at (b) above was not included in the final version of the 2021 FPRSA-R software" (Appendix 4, printed p.83). As of July 2024; original operator retest account, with supplier confirmation reported by NATS. ^f1
- Interim mitigation preceded the permanent software change: "engineering procedures and additional system message filtering were immediately put in place" (§4.3.10, p.43). As of the final investigation; original operator statement about actions after 28 August 2023, without a precise installation time. ^f2
- Patch installation was a separate, later endpoint: "The patch was deployed on the 19th September 2023" (§4.3.10, p.43). Executive summary p.6 more specifically describes the night of 18–19 September. As of 2024 publication; original implementation claim. ^f3
- One recovery obstacle was a server configuration that could not verify the engineer's correct password: "There was a 26-minute delay between the AMS-UK system being ready for use and FPRSA-R being enabled" (§4.3.3, p.30). The same passage identifies change request CR49547; §4.3.10 p.43 records revised procedures. As of the final investigation; original operator reconstruction. ^f4
- The incorporated preliminary account attributes 65,250 cumulative departure-delay minutes across 575 flights to NATS flow regulations on 28 August: "the cumulative impact of the 575 delayed flights" (Appendix B, §7b, p.75). Its footnote states the 65,250-minute figure "has not yet been ratified by EUROCONTROL." This is the September 2023 preliminary figure preserved in the 2024 volume, not an updated final passenger-delay count. ^f5
- The preliminary account estimated cancellations rather than counting a verified incident total: "it is likely that the number exceeds 1,500 for Monday 28th August" (Appendix B, Introduction, p.63). Its later impact section says 5,592 flights operated against a 7,536-flight short-term forecast and warns that the approximately 2,000 fewer flights combine cancellations and flights avoiding UK airspace (p.76). As of September 2023; operator estimate using EUROCONTROL traffic and NATS forecasts. Neither difference is a cancellation count. ^f6
- Formal recovery is narrower than airline recovery: "All regulations were removed by 18:03" (Appendix B, §7b, p.76), while the executive-summary positive outputs say the passenger backlog "lasted the rest of the week" (p.9). As of the investigation; original operator account. Times are presented by the report without an explicit UTC label in these passages; the independent panel labels its corresponding timeline local time. ^f7

## Views

- NATS says the urgent fix permanently addresses the specific failure, including after the corrected 2021-build account (Appendix 4, p.84). This is operator/supplier assurance; the independent panel's July 2024 addendum asks that the claimed efficacy be evidenced to the CAA. ^v1
- The investigation recommends changes to assurance, escalation, supplier engagement, staffing support, flow-management options and communication. It also identifies weak readily accessible evidence of whether lessons from earlier events were followed through (§4.3.9.5, p.42). These are internal findings and recommendations, not proof of completion. ^v2

## Summary

The investigation distinguishes the trigger, the prolonged recovery, and subsequent rectification. Its July 2024 appendix is essential: although a relevant code requirement was already missing in 2018, a separate test then diverted the problematic output for manual processing. The 2021 software rewrite omitted that protection too. The report leaves the earlier narrative intact and appends the correction, so reading only its main findings can misdate the vulnerability.

NATS reports immediate filtering and engineering-procedure mitigation, followed by the patch on 19 September 2023. The recovery also exposed configuration and procedural obstacles, including the 26-minute interval associated in part with password verification. Revisions to incident communication, supplier support, staff training and traffic-volume scenarios were a mixture of completed actions and work underway when the report was compiled.

Its incorporated preliminary report supplies operational impact measures with explicit limits. The 575 delayed flights and 65,250 minutes refer to NATS-attributable regulated departure delay on the incident day; the minute total was unratified. The estimated more than 1,500 cancellations is not a final audited total. The forecast shortfall includes rerouting. These should not be substituted for the independent review's passenger impact estimates or used to infer all downstream delay.

## Key numbers

- 19 September 2023: patch deployed (§4.3.10 p.43; overnight 18–19 September in executive summary p.6).
- 575 delayed flights; 65,250 cumulative delay-minutes, explicitly unratified (Appendix B p.75).
- Likely more than 1,500 cancellations on 28 August, preliminary estimate (Appendix B p.63).
- 18:03: all flow regulations removed; passenger backlog persisted through the week (Appendix B p.76; p.9).

## Methods and limits

Internal staff interviews and system/operational reconstruction; no independent reproduction of code or patch tests in this reading. Different appendices retain different evidence vintages. Main-report historical statements must be read with Appendix 4. The document is marked NATS Public, but its introduction retains wording about dissemination at the CEO's discretion; no full-text reproduction made for this tier-2 note.

## Versions and related review

- Preliminary report delivered 4 September 2023; CAA catalogue version 6 September: https://www.caa.co.uk/publication/download/20648 . The full preliminary text is incorporated as Appendix B in this final volume.
- July 2024 software-history update: Appendix 4, pp.83–84.
- Independent review: [[Independent Review of NATS (En Route) Plc’s Flight Planning System Failure on 28 August 2023]].
