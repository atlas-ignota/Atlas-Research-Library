---
type: topic
title: "Federal cyber directives and verified remediation"
areas: ["Cyber and infrastructure resilience"]
updated: 2026-10-17
written-by: "gpt-6 (Codex)"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Federal cyber directives and verified remediation

**Scope.** US federal emergency cyber directives, their required containment and rebuild steps, agency completion claims, oversight and the limits of public verified-remediation evidence. These are institutional precedents for mandatory response, with no assumption that agency-system powers apply to private AI deployments. [[Verifying a threat is gone after eviction or eradication]] covers absence verification; [[Hardware control authority and firmware recovery]] covers compromised firmware.

**Read this first.** This organizes the library’s source-note readings and preserves their edition, attribution and verification limits. Original publications and experiments were not independently rechecked in this organizer pass.

## Overview

- **ED 21-01 required affected Orion devices disconnected or powered down and a dated completion report.** [Cybersecurity and Infrastructure Security Agency 2020 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CISA%20ED%2021-01%20-%20deadlines%20extensions%20and%20closure.md)
- **DHS reports 99% of reported affected SolarWinds instances confirmed disconnected by August 2021, without publishing the instance denominator.** [United States Department of Homeland Security 2022 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/DHS%20FY2021-2023%20Annual%20Performance%20Report%20-%20emergency%20directive%20outcomes.md)
- **ED 21-02 imposed immediate Exchange disconnection on specified compromise/forensic-capability branches.** [Cybersecurity and Infrastructure Security Agency 2021 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CISA%20ED%2021-02%20-%20Exchange%20rescans%20hardening%20and%20closure.md)
- **CISA dates its own CSAT intrusion to January 23–26, 2024, after the initial Ivanti mitigation deadline.** [Cybersecurity and Infrastructure Security Agency undated f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CISA%20CSAT%20Ivanti%20notification%20-%20discovery%20and%20isolation.md)
- **The ten-directive retirement announcement permits either completed actions or incorporation into BOD 22-01 as the retirement basis.** [Cybersecurity and Infrastructure Security Agency 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CISA%20retirement%20of%20ten%20emergency%20directives%20-%20limits%20of%20closure%20evidence.md)

## Facts

### Directive-specific actions and reported completion

- **Cybersecurity and Infrastructure Security Agency (undated).** CISA says disconnection occurred "Within 72 hours of the ED" and that "all FCEB agencies that reported using an affected version had disconnected them" (printed p. 4, SolarWinds paragraph). As of the December 2020 response; original CISA operational claim, conditional on agencies reporting affected software. Neither the agency denominator nor device count is supplied. [Cybersecurity and Infrastructure Security Agency undated f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CISA%202020%20Year%20in%20Review%20-%20SolarWinds%20disconnection%20within%2072%20hours.md)
- **Cybersecurity and Infrastructure Security Agency (undated).** CISA dates the CSAT intrusion to "January 23-26, 2024" (opening paragraph). As described in the notification, accessed October 15, 2026; original affected-agency account. These dates follow the original January 22 mitigation deadline and precede February's universal disconnection order. [Cybersecurity and Infrastructure Security Agency undated f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CISA%20CSAT%20Ivanti%20notification%20-%20discovery%20and%20isolation.md)
- **Cybersecurity and Infrastructure Security Agency (2020).** Initial completion reports were due at noon EST December 14, 2020, attesting that affected devices were "either disconnected or powered down" (original Required Actions 5). As of December 13, 2020; original directive requirement, not a count of compliant agencies. [Cybersecurity and Infrastructure Security Agency 2020 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CISA%20ED%2021-01%20-%20deadlines%20extensions%20and%20closure.md)
- **Cybersecurity and Infrastructure Security Agency (2021).** Agencies finding compromise, or lacking forensic expertise, were to "Immediately disconnect" Exchange servers; initial status reports were due noon EST March 5, 2021 (original Required Actions 3 and 5). As of March 3, 2021; original conditional order, not all servers unconditionally rebuilt. [Cybersecurity and Infrastructure Security Agency 2021 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CISA%20ED%2021-02%20-%20Exchange%20rescans%20hardening%20and%20closure.md)
- **Cybersecurity and Infrastructure Security Agency (2024).** The original mitigation-import deadline was January 22, 2024, followed by the external integrity checker "Immediately after importing" the XML file (original Required Actions 1–2). As of January 19, 2024; original requirement, not a measured completion rate. [Cybersecurity and Infrastructure Security Agency 2024 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CISA%20ED%2024-01%20-%20Ivanti%20disconnection%20rebuild%20and%20status%20reporting.md)
- **Cybersecurity and Infrastructure Security Agency (2025).** September 2025 guidance required compromised devices be disconnected, "but do not power off" (original Required Actions 2). As of September 25, 2025; original directive preserving forensic access. [Cybersecurity and Infrastructure Security Agency 2025 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CISA%20ED%2025-03%20-%20Cisco%20persistence%20and%20revised%20recovery%20requirements.md)
- **Easterly (2024).** Easterly states CISA "rapidly complied" with ED 24-01 for its own systems, including those affected (Exhibit 1, first page). As of August 1, 2024; original agency claim, without the exact compliance date or action-level evidence. [Easterly 2024 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CISA%20letter%20to%20Grassley%20-%20Ivanti%20compliance%20and%20two%20compromised%20systems.md)
- **Cybersecurity and Infrastructure Security Agency (2026).** CISA retired ten directives on January 8, 2026; its rationale says required actions were "successfully implemented or are now encompassed" by BOD 22-01 (opening explanation). Original administrative announcement, not a claim that all ten had the same closure basis. [Cybersecurity and Infrastructure Security Agency 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CISA%20retirement%20of%20ten%20emergency%20directives%20-%20limits%20of%20closure%20evidence.md)
- **United States Department of Homeland Security (2022).** For SolarWinds, DHS reports "99 percent of reported affected instances" confirmed disconnected as of August 2021 (printed p. 161, ED 21-01 paragraph). Original DHS/CISA aggregate; the number of instances and discovery completeness are not disclosed. [United States Department of Homeland Security 2022 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/DHS%20FY2021-2023%20Annual%20Performance%20Report%20-%20emergency%20directive%20outcomes.md)
- **Federal Deposit Insurance Corporation (2024).** FDIC says it "fully complied" with the two BODs and two EDs spanning FY2023 into FY2024, then says for ED 24-01: "The FDIC completed all required actions" (printed p. 9). As of the June 30, 2024 publication; original agency self-report. No dates of individual action completion or appliance count are supplied. [Federal Deposit Insurance Corporation 2024 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/FDIC%202024%20Report%20on%20Cybersecurity%20and%20Resilience%20-%20Ivanti%20compliance.md)
- **Burgan (2024).** Burgan reports Goldstein identified "around 15 Federal agencies" using the products and said "They have mitigated those vulnerabilities" (opening press-call paragraphs). As of January 19, 2024; repeats the named CISA official's operational claim. This is initial temporary mitigation before the January 22 deadline, not proof of later February disconnection or rebuild completion. [Burgan 2024 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Ivanti%20January%2019%20CISA%20briefing%20-%20about%2015%20agencies%20initially%20mitigated.md)

### Public oversight scope and unpublished findings

- SEC OIG’s August 2021 notice confirms an ED 21-01 review but withholds the management letter as sensitive and nonpublic. It establishes review existence without public findings, compliance counts or verified eviction. [United States Securities and Exchange Commission 2021 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/SEC%20OIG%20SolarWinds%20compliance%20review%20-%20public%20withholding%20notice.md)

## Views

No separate views retained in this light organizing pass.

## Contradictions

CISA’s assertion of rapid initial Ivanti compliance coexists with its later CSAT compromise disclosure. Initial mitigation, later disconnection, rebuilding and verified eradication are separate endpoints.

## Key numbers

Counts, costs and clocks remain with their source-specific population and endpoint in Facts and Views.

## Open questions

No directly matching existing Q-note was found in the shared knowledge question filenames. Neighboring topic notes retain the related questions.

## Gaps

- Action-level agency/device denominators, actual completion dates and independent residual-access testing after rebuilds.
- Matched evidence linking each closure decision to completed technical action, rather than assuming a common verified-eviction basis.

## Sources

- [2020 Year in Review](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CISA%202020%20Year%20in%20Review%20-%20SolarWinds%20disconnection%20within%2072%20hours.md) · tier 1 · report · undated
- [Annual Performance Report, Fiscal Years 2021–2023](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/DHS%20FY2021-2023%20Annual%20Performance%20Report%20-%20emergency%20directive%20outcomes.md) · tier 1 · report · 2022
- [Chemical Security Assessment Tool (CSAT) Ivanti Notification](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CISA%20CSAT%20Ivanti%20notification%20-%20discovery%20and%20isolation.md) · tier 1 · webpage · undated
- [ED 21-01: Mitigate SolarWinds Orion Code Compromise (Closed)](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CISA%20ED%2021-01%20-%20deadlines%20extensions%20and%20closure.md) · tier 1 · report · 2020
- [ED 21-02: Mitigate Microsoft Exchange On-Premises Product Vulnerabilities (Closed)](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CISA%20ED%2021-02%20-%20Exchange%20rescans%20hardening%20and%20closure.md) · tier 1 · report · 2021
- [ED 24-01: Mitigate Ivanti Connect Secure and Ivanti Policy Secure Vulnerabilities](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CISA%20ED%2024-01%20-%20Ivanti%20disconnection%20rebuild%20and%20status%20reporting.md) · tier 1 · report · 2024
- [ED 25-03: Identify and Mitigate Potential Compromise of Cisco Devices](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CISA%20ED%2025-03%20-%20Cisco%20persistence%20and%20revised%20recovery%20requirements.md) · tier 1 · report · 2025
- [2024 Report on Cybersecurity and Resilience](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/FDIC%202024%20Report%20on%20Cybersecurity%20and%20Resilience%20-%20Ivanti%20compliance.md) · tier 2 · report · 2024
- [CISA Retires Ten Emergency Directives, Marking an Era in Federal Cybersecurity](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CISA%20retirement%20of%20ten%20emergency%20directives%20-%20limits%20of%20closure%20evidence.md) · tier 3 · post · 2026
- [CISA: Ivanti Vulnerability ‘High Potential’ for Compromise on Agency Systems](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Ivanti%20January%2019%20CISA%20briefing%20-%20about%2015%20agencies%20initially%20mitigated.md) · tier 3 · article · 2024
- [Final Management Letter: Review of the SEC’s Compliance With CISA Emergency Directive 21-01 and Initial Response to the SolarWinds Compromise](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/SEC%20OIG%20SolarWinds%20compliance%20review%20-%20public%20withholding%20notice.md) · tier 3 · report · 2021
- [Letter to Senator Charles E. Grassley regarding the January 2024 Ivanti incident](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CISA%20letter%20to%20Grassley%20-%20Ivanti%20compliance%20and%20two%20compromised%20systems.md) · tier 3 · testimony · 2024

