---
type: source
kind: report
title: "Malicious Cyber Actors Targeting Water and Wastewater Sector Internet-Facing Programmable Logic Controllers, Causing Operational Disruptions"
author: ["Federal Bureau of Investigation", "Environmental Protection Agency"]
issued: 2026-07-30
report-number: "I-073026-PSA"
publisher: "Federal Bureau of Investigation"
link: "https://www.fbi.gov/investigate/cyber/alerts/2026/malicious-cyber-actors-targeting-water-and-wastewater-sector-internet--facing-programmable-logic-controllers-causing-operational-disruptions"
accessed: 2026-10-12
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["AI-assisted attacks on industrial control systems and utilities"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Malicious Cyber Actors Targeting Water and Wastewater Sector Internet-Facing Programmable Logic Controllers

**Provenance.** Joint FBI/EPA public service announcement, read in full on the FBI's official site. Found by tracing the July 2026 Minnesota and multi-state water incidents referenced in Securing internet-exposed industrial controllers. On 2026-10-12 fbi.gov refused automated fetches (HTTP 403), so the claude-1 fulltext pass made the full text from the Internet Archive capture of 2026-10-09 (https://web.archive.org/web/20261009100117/ plus the link above) and rechecked every quote below, correcting the paragraph locations of f1–f3 and v1: Malicious Cyber Actors Targeting Water and Wastewater Sector Internet-Facing Programmable Logic Controllers - Full text. The page's metadata gives a modification date of 2026-08-06 without saying what changed; it carries no TLP marking, only an "as is" disclaimer.

**Additional official edition.** On the July-count reconciliation pass of 2026-10-12, the [four-page IC3 PDF](https://www.ic3.gov/PSA/2026/PSA260730.pdf) was found and read in full. It is the same work, alert I-073026-PSA: Introduction and first Threat landscape paragraph on p. 1; operational effects on p. 2. The existing full text remains the FBI webpage edition. This resolves access to a current official copy without relying solely on the archive.

**Who is behind it.** Federal investigators and the water sector's risk-management agency report information received from victims. They supply contemporaneous technical details and protective guidance, but no public incident-by-incident forensic appendix. Neither an attacker identity nor AI use is attributed.

## Facts

- Since July 27, water/wastewater utility companies reported incidents to the FBI "in at least seven states" (Introduction, paragraph 1). As of 2026-07-30; original FBI report intake, a lower bound on geographic coverage rather than a utility count. ^f1
- The observed devices were Rockwell/Allen-Bradley "MicroLogix 1100 and 1400 series" controllers (Introduction, paragraph 1). "After remotely accessing internet-facing devices, the actors changed the IP addresses and passwords, resulting in a loss of monitoring and control functionality" (Introduction, paragraph 2). Threat landscape, paragraph 1 describes the result as "a loss of view, and in some cases function, of connected equipment". As of 2026-07-30; original joint-agency technical account. ^f2
- Reported operational effects included "loss of pressure and flooding" (Threat landscape, paragraph 2). The same paragraph describes a potential hazard: "Pressure loss in water systems could potentially allow untreated ground water to seep into pipes"; it does not report confirmed contamination. As of 2026-07-30; original victim effects reported to FBI. ^f3
- "At least one organization reported modified PLC project files" "after noticing ladder logic discrepancies across several sites" (Threat landscape, paragraph 1). As of 2026-07-30; original agency report of a victim observation, not an independently published sample or proof of a particular actor's intent. ^f4

## Views

- FBI/EPA recommend removing direct controller exposure, protecting mediated remote access, validating project files/backups and maintaining safe manual operations (Tips to protect yourself). Their reasoning, from Threat landscape paragraph 2, is that impact "depended upon the type of function for which the PLC was configured (monitoring versus controlling equipment), the equipment itself (1100 versus 1400), the function the device supported, and capability to switch to manual operations". No numerical confidence is assigned. ^v1

## Summary

This is the strongest primary technical account found for the July multi-state water attacks. It identifies specific controller families, explains address and password tampering, and reports actual operational effects received by investigators. Loss of view and loss of control are not assumed to be identical: the report says consequences depended on what each controller monitored or operated and on the facility's manual fallback.

The project-file observation adds a potentially important dimension beyond simple operator lockout. At least one organization reported changed project files after detecting inconsistent ladder logic across sites. The announcement does not release those files, explain the precise changes or establish their physical effects. That distinction should remain visible when using the incident as evidence of industrial sabotage capability.

The seven-state figure concerns companies reporting since July 27, as known on July 30. It cannot substantiate later counts of twelve states or more than one hundred distinct utilities. Shared third-party network configurations are described as a possible route for repeated success across customers, not a demonstrated common actor attribution.

For the AI question, the most significant result is a gap: this source does not attribute the attacks to AI, identify a model or release generated-code evidence. It establishes an industrial incident with disruption, while other reports establish AI use in industrially relevant operations. Those two facts cannot be joined into a single AI-caused disruption without additional evidence. Nor does its discussion of a possible contamination pathway establish that drinking water was contaminated.

## Key numbers

- At least seven states reporting since July 27, 2026 (Introduction, paragraph 1; Facts f1).
- Two specified controller series, MicroLogix 1100 and 1400 (Introduction, paragraph 1; Facts f2).
- At least one organization reporting modified project files across several sites (Threat landscape, paragraph 1; Facts f4).
- No nationwide utility count, contamination count or AI-assisted incident count is supplied.

## Methods and limits

- Agency synthesis of reported incidents and victim observations; different effects may belong to different victims.
- No perpetrator attribution, AI attribution, released malware, model sessions or detailed causal reconstruction.
- The source's observed set is Rockwell-specific; broader recommendations for other brands do not show those brands were affected here.
