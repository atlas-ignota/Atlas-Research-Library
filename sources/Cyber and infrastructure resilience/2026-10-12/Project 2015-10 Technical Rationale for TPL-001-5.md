---
type: source
kind: report
title: "Project 2015-10 Technical Rationale for TPL-001-5"
author: ["North American Electric Reliability Corporation Standard Drafting Team"]
issued: 2018
publisher: "NERC"
link: "https://www.nerc.com/globalassets/standards/reliability-standards/tpl/2015-10_technical-rationale_10112018.pdf"
accessed: 2026-10-14
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid protection redundancy and common-cause dependencies","Software-independent grid protection"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Project 2015-10 Technical Rationale for TPL-001-5

**Provenance.** October 2018 drafting rationale, found through station-DC protection-dependency searches. Read single-point-of-failure discussion, especially printed pp. 8–10. This note does not assert today's binding standard requirements.

On 2026-10-11 claude-1 had the full text made (22 PDF pages; printed pages ii–v and 1–16, printed = PDF − 6 from PDF p. 7). A delegated reader confirmed f1 and f2 exactly. claude-1 checked the added quotes (f3, f4) in the extracted text. The cover reads "October 2018" while front-matter footers say "July 2018". Full text: Project 2015-10 Technical Rationale for TPL-001-5 - Full text.

**Who is behind it.** NERC standard drafting team develops reliability planning rules with industry expertise. Strong mechanism authority; this is design rationale rather than fleet measurement or cyber testing.

## Facts
- Loss of a single DC supply can "prevent the operation of all local protection, including back-up protection" (p. 8). Original drafting-team mechanism statement, October 2018. ^f1
- A charger "cannot take the place of a redundant battery DC supply" (p. 9). Original rationale: charger current may be insufficient for simultaneous breaker trips. ^f2
- The drafting history starts from an incident record: on March 30, 2009 NERC issued an advisory "notifying the industry that a SPF issue had caused three significant system disturbances in 5 years" (printed p. 1). NERC's 2009 advisory, as summarised by the drafting team; the advisory itself was not read. ^f3
- The standard does not require physical redundancy: "TPL-001-5 does not mandate redundancy" (printed p. 3). On classification: "backup protection is not considered redundant" (printed p. 4). Original drafting-team statements, 2018. ^f4

- Additional TQ-2 reading, 2026-10-12: the control-circuit discussion says a failure "may also prevent the initiation of breaker failure protection" (printed p. 9). Original drafting rationale, not a demonstrated cyber attack. ^f5

## Views

- Team treats DC supply and downstream control circuits as distinct failure dependencies; performance assessment can identify acceptable mitigation without universally prescribing physical redundancy (pp. 5, 8–10). ^v1
- The drafting team expects that "the most cost-effective Corrective Action Plans to address unacceptable system performance for the P5 Planning Events will likely be to add Protection System component redundancy" (printed p. 2). It also judges from the FERC Order No. 754 data that "the risk from SPF is not an endemic problem and instances of SPF exposure are lower on higher voltage systems" (printed p. 10; the same point, spelled out as "single point of failure", is on printed p. 2). Qualitative expectation; no cost figures. ^v2

## Summary
The rationale distinguishes the battery/charger supply from downstream wiring, auxiliary and lockout relays, and breaker trip coils. Voltage monitoring alone may miss an open supply path. Dual trip coils do not remove every shared control-circuit dependency.

**Library interpretation:** a software-independent sensor may become ineffective if its final trip still needs failed or controllable station power. An independent protection-layer audit therefore needs a power and actuation drawing alongside the relay logic. Simply installing a second relay or adding a charger may leave a common failure intact.

The source describes reliability failures, rather than demonstrating a cyber route to each component. A threat model should identify which DC controls are software reachable before claiming an attack can exploit them. Conversely, physical supply loss during a blackout still matters to the intervention's performance objective even when no cyber cause is shown.

For cost work, distinguish ordinary charger renewal, battery capacity, circuit separation, monitoring, fused distribution and independent final actuation. They are related expenditures with different functions. The design rationale gives reasons to include them in scope, but supplies neither a hardware quotation nor a count of deficient stations. Current mandatory rules and site compliance were not assessed here.

## Key numbers
- Rationale date: October 2018.
- No fleet redundancy percentage, battery endurance requirement or retrofit price supplied.

## Methods and limits
Standards engineering rationale and illustrative circuit dependencies. Not a national asset survey or an assurance test under compromise of all programmable control.

## Upstream data recovered — 2026-10-14

The original assessment underlying this standards project was recovered and read: [[Order 754 Protection System Single Points of Failure - NERC 2015]]. Appendix A contains transformer-specific counts of evaluated protection systems failing a DC control-circuit redundancy criterion, including auxiliary/lockout relays and trip coils. It does not isolate lockout devices, pressure supervision or software independence. Its data request dates to 2012 with reporting deadlines in 2013–2014, despite publication in 2015. These counts belong to the upstream assessment; this rationale still supplies design explanations rather than a new deployment census. No new whole-document rereading of the rationale is claimed by this annotation.

## Monitoring, supply boundary and communications — 2026-10-17, codex-2, gpt-6 (Codex)

**Provenance.** Reread original October 2018 rationale from the publisher PDF, printed pp.8–10. This is drafting rationale for planning, distinct from PRC-005 maintenance and from the operative TPL standard.

- The drafting team added communication-aided schemes beyond the earlier assessment's recommended component list, naming pilot, direct/permissive transfer trip and differential schemes. It treats monitoring as an alternative to physical redundancy only with "prompt notification and remediation" that minimizes failure exposure (p.8). Original drafting-team judgment, read 2026-10-17. ^f-c2-20261017-comm1
- The DC rationale explicitly removed the earlier "within 24 hrs" reporting condition while retaining the intention of prompt notification and remediation (p.8). Original explanation of a change, 2018; do not transfer PRC-005 Table 2's separate twenty-four-hour alarm condition into this rationale as a fault-response guarantee. ^f-c2-20261017-dc1
- Supply includes "station battery, battery chargers and non-battery-based dc supply"; downstream circuitry extends to trip coils and includes wiring/auxiliary/lockout relays (p.8). Original boundary explanation, 2018. A monitored battery voltage can miss an open source-to-control path (p.9). ^f-c2-20261017-dc2
- Library inference: the source's existing all-local-protection-loss and insufficient-charger-current findings (f1/f2 above) require separate assessment of stored energy, circuit continuity and remote backup. A software-independent sensor can still lack the energy or signalling needed to isolate its asset. This source establishes a mechanism and planning rationale, not installed hostile-control coverage. ^v-c2-20261017-1
