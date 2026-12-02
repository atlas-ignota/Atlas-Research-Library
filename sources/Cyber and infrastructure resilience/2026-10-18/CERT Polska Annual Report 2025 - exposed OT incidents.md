---
type: source
kind: report
title: "Annual report from the actions of CERT Polska 2025. The Polish security landscape."
author: ["CERT Polska team"]
issued: 2026-04-08
publisher: "NASK National Research Institute"
link: "https://cert.pl/en/uploads/docs/Report_CP_2025.pdf"
accessed: 2026-10-18
license: "Creative Commons Attribution 4.0 International (CC BY 4.0)"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial cyberattacks and manual service continuity"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Annual report from the actions of CERT Polska 2025. The Polish security landscape.

**Provenance.** National responder's annual report. Read cover/licence and printed pp. 80–83 (#SafeIndustry), not all report sections. [Publication page, 8 April 2026](https://cert.pl/en/posts/2026/04/annual-report-2025/). English and Polish editions are versions of this work; their pagination differs. Full text: CERT Polska Annual Report 2025 - exposed OT incidents - Full text.

**Who is behind it.** CERT Polska within NASK, Poland's national research institute and national CSIRT. Direct incident and notification access; self-reports its own protective programme. Victims and incident dates are withheld in the passages read.

## Facts

- Hackers logged into an unnamed water-treatment plant and changed pump settings, depleting stored water. After control values were restored and tanks refilled, supply returned (p. 80: "once the tanks were refilled, water supply was restored"). Reported April 2026 about 2025; original national responder account. ^f1
- The result was "a water supply outage lasting approximately 6 hours for around 2,500 residents of the municipality" (p. 80). Same dates; original account of an actual physical service effect, not an attacker's claimed effect. No town or exact event day given. ^f2
- For a regasification plant, CERT reports that a hacktivist group published Telegram footage "showing how it changed operating parameter settings" (p. 81). Same dates; report of a recording, without an operator-confirmed physical or customer effect. ^f3
- The remote-desktop programme tested exposed VNC access and notified responsible entities/CSIRTs; Figure 33 is a municipal wastewater panel "to which we gained access using a simple password" (pp. 81–82). As of 2025 programme; original defender access, not another criminal attack. ^f4

## Views

- CERT describes VNC as an easy attack vector because of obsolete or absent authentication and simple passwords; HMI access is visually useful for publicity (p. 81). It reports observing hacktivists among exploiters, without a named group or Russian-state attribution for the water outage. ^v1

## Summary

The #SafeIndustry section supplies a clear confirmed service interruption: attackers changed pump settings at an unnamed water-treatment plant, exhausted tank reserves and interrupted water supply for approximately six hours to about 2,500 residents. Recovery required both regaining access and resetting control values, followed by refilling the tanks. The report does not identify the municipality or give an exact date. It should therefore not be assigned automatically to Szczytno, Tolkmicko or any other named media case.

The adjacent regasification example has a weaker evidential endpoint. CERT describes a Telegram recording of a group changing settings but does not report an output change, gas interruption or independent operator confirmation. The subsequent VNC discussion includes CERT's own successful protective access to exposed systems. Those panels are evidence of exposure and defender verification, not a denominator of attacker successes.

The programme observes exposed interfaces across small hydropower, wastewater, building management, HVAC and pools. It reports contacting owners and forwarding information to the relevant CSIRT. These are operational observations rather than a representative prevalence survey or a measured remediation outcome. Publicity, compromise, process effects and notification therefore need separate fields.

## Key numbers

- Approximately six-hour outage; approximately 2,500 residents (p. 80; f2).
- Figure 31 is regasification footage; Figures 32–33 are water/wastewater panels (pp. 81–82).
- No exact incident date, named water operator or campaign-wide victim count in the section.

## Methods and limits

Responder reconstruction plus exposed-device monitoring and attacker footage. Read only the relevant programme pages. No source connects the anonymous outage to a named town; prosecutor reporting is a separate account, partly repeating this report.
