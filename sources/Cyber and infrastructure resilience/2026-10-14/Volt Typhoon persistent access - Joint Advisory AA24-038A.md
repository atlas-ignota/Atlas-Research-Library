---
type: source
kind: report
title: "PRC State-Sponsored Actors Compromise and Maintain Persistent Access to U.S. Critical Infrastructure"
author: ["Cybersecurity and Infrastructure Security Agency","National Security Agency","Federal Bureau of Investigation","U.S. Department of Energy","U.S. Environmental Protection Agency","U.S. Transportation Security Administration","International partner agencies"]
issued: 2024-02-07
publisher: "CISA, NSA, FBI and partners"
link: "https://www.cisa.gov/news-events/cybersecurity-advisories/aa24-038a"
report-number: "AA24-038A"
accessed: 2026-10-14
license: "TLP:CLEAR; subject to standard copyright rules"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Verifying a threat is gone after eviction or eradication"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# PRC State-Sponsored Actors Compromise and Maintain Persistent Access to U.S. Critical Infrastructure

**Provenance.** Joint advisory based on U.S. agencies' incident responses, found through official threat-advisory searches. Read the summary, activity overview, lateral-movement/collection findings and incident-response sections of the 45-page PDF, updated March 7, 2024. [Retrieved edition](https://www.cisa.gov/sites/default/files/2024-03/aa24-038a_csa_prc_state_sponsored_actors_compromise_us_critical_infrastructure_3.pdf). The May 2023 advisory AA23-144A is a predecessor, not another edition of this work.

**Who is behind it.** Investigating U.S. security agencies, sector agencies and Five Eyes partners. They have incident-response access unavailable publicly, but publish neither a victim roster nor the forensic records needed to reproduce attribution. The disruption objective is an intelligence assessment, distinguished below from observed access.

## Facts

- Agencies observed compromises in four named sectors: "Communications, Energy, Transportation Systems, and Water and Wastewater Systems" (p. 6). As of February 7, 2024; original multi-incident observations of **IT networks**, including continental/noncontinental United States and Guam. No total number of operators is published. ^f1
- Some victims had very long dwell: "maintaining access and footholds within some victim IT environments for at least five years" (p. 3). As of February 2024; original observations described as indications, not five years at every victim. ^f2
- OT access was more than hypothetical in at least one incident: "moved laterally to a control system and were positioned to move to a second control system" (p. 7). Same date; original confirmed-compromise account, without identifying the operator or reporting destructive actuation. ^f3
- In a water/wastewater case, actors moved through IT systems over nine months; "The vCenter server was adjacent to OT assets" (p. 13). Stored PuTTY profiles potentially exposed water plants, wells, a substation and other systems (pp. 13–14); original findings, with **potential** access distinguished from proven use of each profile. ^f4
- Repeated access validation occurred: "Volt Typhoon methodically re-targets the same organizations over extended periods" (p. 8). Original observations as of February 2024; this is not a dataset of return after completed remediation. ^f5

## Views

- CISA/NSA/FBI assess with high confidence that IT footholds are intended to enable OT disruption during crisis or conflict (pp. 2, 6–7), reasoning from target selection, discovery and persistence rather than conventional intelligence collection. This is a forecast of intent, not a recorded destructive outcome. ^v1
- Responders should "assume full domain compromise" (p. 20), disconnect with operational care, reset credentials, audit appliance configurations and assess confidence before reconnecting (pp. 20–22). These are recommendations, not proof that recipients completed them. ^v2

## Summary

This is the central official record establishing persistent Volt Typhoon access across four U.S. infrastructure sectors. It synthesizes multiple incident responses, including smaller organizations with limited defenses serving important locations or larger operators. The public record gives neither a victim list nor a denominator, so it cannot establish how much of any sector was compromised.

Observed activity includes reconnaissance, compromised administrator accounts, repeated credential theft and targeted log deletion. One confirmed intrusion reached a control system. A separate anonymized water/wastewater example describes nine months of movement through a file server, domain controller, management server and vCenter adjacent to OT. Potential access through stored sessions should not be upgraded into confirmed manipulation of all the listed assets.

Agencies infer a destructive prepositioning objective with high confidence. The technical evidence supports substantial access and knowledge; it does not document a resulting outage or physical damage. Long dwell and repeated re-targeting also do not measure failed eviction. The incident-response guidance demands coordinated domain and appliance remediation; the advisory supplies no completion counts or follow-up audit of affected operators. Removing the KV botnet's proxy routers is a separate operation from eliminating these credentials and footholds.

## Key numbers

- Four named primary sectors (pp. 2, 6; f1).
- At least five years' indications of access at **some** victims (p. 3; f2).
- Nine-month water/wastewater movement sequence (p. 13; f4).
- No published operator total, eviction denominator or recurrence rate.

## Methods and limits

Multi-incident government synthesis; underlying cases anonymized. Read scope is stated in Provenance; command/IOC appendices preserved for reference but not independently investigated. Intent, potential OT access, confirmed control-system access and destructive effect are different endpoints. Findings are dated 2024, not a census of presence in October 2026.
