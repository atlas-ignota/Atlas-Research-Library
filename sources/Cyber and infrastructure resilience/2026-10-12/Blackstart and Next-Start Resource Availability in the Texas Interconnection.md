---
type: source
kind: report
title: "Blackstart and Next-Start Resource Availability in the Texas Interconnection"
author: ["Federal Energy Regulatory Commission staff","North American Electric Reliability Corporation staff","Regional Entity staff"]
issued: 2023-12-19
publisher: "Federal Energy Regulatory Commission"
link: "https://www.ferc.gov/sites/default/files/2023-12/Blackstart%20Report.pdf"
accessed: 2026-10-12
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Gas and telecommunications during prolonged blackouts", "Critical grid asset selection and restoration targets"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Blackstart and Next-Start Resource Availability in the Texas Interconnection

**Provenance.** December 2023 joint staff study. On 2026-10-12 extended the previous reading to selected fuel, dependency, testing and communications passages, printed pp.14–38. Release date verified on FERC's official landing page. Full text: Blackstart and Next-Start Resource Availability in the Texas Interconnection - Full text.

**Who is behind it.** Joint FERC/NERC/regional staff with Texas regulatory and participating-entity input. The report expressly does not speak for the institutions. Cold-weather readiness focus, not a cyberattack experiment.

## Facts

- The next procurement cycle was to require on-site alternate fuel for a "minimum of 72 hours at maximum output" (p.16). Original report of the ISO's announced policy as of December 2023, for the 2024 cycle; exemptions possible. Fuel endurance is not restoration completion. ^f1
- Procurement used a model that "simulates restoration of peak load" (p.16, footnote 40), considering loads, fuel infrastructure and transmission, followed by manual review. Original process account, same date. ^f2
- December 2023 model assumes "uninterrupted" gas during blackout (p.14, footnote 33). Original assumption. ^f3
- December 2023 gas participants report a "limited number" of production/processing facilities with backup (p.27). Original accounts. ^f4
- December 2023 participant's alternate-fuel start needs primary fuel or "external power sources" (p.18). Original account. ^f5
- December 2023 participant reports oil replenishment taking "7 to 20 days" (p.27). Original account; not fleet-wide. ^f6
- December 2023 participants report "satellite phones" and priority-call alternatives (p.38). Original accounts; endurance unspecified. ^f7

## Views

- Joint staff recommend coordinating electric/gas restoration dependencies and improving testing and fuel arrangements (Executive Summary). Qualitative reliability recommendations; no 72-hour cyber-restoration prediction. ^v1
- Staff recommend alternate-fuel-only tests and coordinated gas/electric restoration (pp.30–35); qualitative, December 2023. ^v2

## Summary

The relevant 72-hour number applies to blackstart fuel supply. It does not establish how quickly demand can be restored. The selection process instead seeks resources capable of supporting restoration through a model and subsequent engineering review.

Library inference: preserve fuel endurance as an independent acceptance condition. A unit that starts successfully may still fail before the system reaches a sustainable operating state. Fuel continuity, replenishment and the electricity needed by fuel infrastructure belong in the restoration dependency inventory.

The optimization-tool description is a promising public example of selecting facilities by required restoration function. It does not disclose sufficient implementation detail to reproduce a national asset screen. A survivability programme should test the dependency loop between fuel and electricity under the same hostile-control assumptions as the electrical plan.

Library inference for TQ-7: demonstrate startup with gas and external electricity unavailable, then carry the intended island's load until its gas dependencies have functioning power. Include fuel delivery, auxiliary power, communication endpoints and intermediate equipment in that demonstration. Priority calling can relieve congestion only where the underlying network works; an alternative handset is not proof of an independent path.

## Key numbers

- 72 hours at maximum output: p.16; planned alternate-fuel requirement.
- The study describes possible exemptions and does not demonstrate fulfilment by every resource.
- 72–96 hours: some participants' maximum-output fuel stocks, p.14; pipeline endurance remains unmeasured.

## Methods and limits

Texas cold-weather study with process descriptions and participant information. Reported 2024 policy is not independently verified as current implementation here.

Nine Texas participants, selected interviews/document review; no representative gas-backup or independent-link census. Library inference: check shared power, backhaul and control dependencies separately.
