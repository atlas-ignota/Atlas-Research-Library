---
type: source
kind: legislation
title: "Security of Critical Infrastructure Act 2018, compilation 9: Part 3A serious-incident intervention powers"
author: ["Parliament of Australia"]
issued: 2026-06-04
publisher: "Federal Register of Legislation; Office of Parliamentary Counsel"
link: "https://www.legislation.gov.au/C2018A00029/2026-06-04/2026-06-04/text/1/pdf"
report-number: "Act No. 29, 2018; compilation 9; C2026C00213"
accessed: 2026-10-14
license: "CC BY 4.0, excluding Commonwealth Coat of Arms and separately noted material"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["State infrastructure disconnection powers and service dependencies"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# SOCI Act — Australian intervention and disconnection powers

**Provenance.** Official current compilation, found by a parallel legal reader and checked against the downloaded Act. Read definitions and relevant Part 3A provisions, especially printed pp.164–177 and 186–190. [Register metadata](https://www.legislation.gov.au/C2018A00029/latest/details) identifies compilation 9, effective June 4, 2026, registered June 5; the PDF records a replacement authorized version registered June 26. Full text archives the entire compilation, with focused reading distinguished from archival coverage: SOCI Act - Australian intervention and disconnection powers - Full text.

**Who is behind it.** Australian Parliament enacted the Act; the Office of Parliamentary Counsel prepares the compilation, and Home Affairs administers it according to the Register. This is legal text.

## Facts

- Section 5 defines the intervention agency: "authorised agency means ASD" (printed p.7). Sections 35AB, 35AX and 35AZ establish a chain of ministerial authorization, a departmental Secretary's request and agency execution; §35AJ reserves the authorization power to the Minister personally (pp.164–177, 186–188). As of the in-force 2026-06-04 compilation, checked 2026-10-14; original law. ^f1
- Intervention authorization requires agreement from the "Prime Minister" and "Defence Minister" (§35AB(13), pp.168–169). As of the same compilation; original law. This additional approval concerns agency intervention, rather than every information-gathering or action direction. ^f2
- Authorized acts include permission to "remove or disconnect" a computer or device from a network forming part of the relevant asset (§35AC(h), p.170), alongside program/data modification and removal powers. Same as-of basis; original law, not an exercise record. ^f3
- In deciding proportionality the Minister must consider effects on "the functioning of the asset" and intervention consequences (§35AB(11), p.168); action directions have corresponding operational-impact considerations (§35AB(8), p.167). Same as-of basis; original law. ^f4
- Agency intervention must concern a cyber incident; ordinary action directions must be inadequate, relevant entities unwilling or unable to take reasonable steps, and the specified response necessary, proportionate and "technically feasible" (§35AB(10), pp.167–168). Section 35AB(1) or (1A) supplies additional serious-impact/emergency and inadequate-regulatory-response gates (pp.164–165). Same as-of basis; original law. ^f5
- A ministerial authorization's specified period must not exceed "20 days", although a fresh authorization is possible and must consider prior repetitions (§35AG, pp.174–175). Same as-of basis; original law. ^f6

## Views

No empirical forecast or executive judgment is established by the statutory text. Its mandatory proportionality and operational-impact provisions encode a legislative constraint on intervention. ^v1

## Summary

Australia supplies a concrete answer for serious cyber incidents affecting covered infrastructure. The law distinguishes a direction to the operator from intervention by a government agency. Direct agency intervention requires personal ministerial authorization with Prime Minister and Defence Minister agreement; the Secretary then requests specified ASD acts. Disconnecting computers, altering software and removing equipment are expressly available technical effects. These are bounded powers attached to an incident and assets, rather than a universal license to disable any dangerous model.

The statute also directly addresses the question's cost side. Proportionality must account for the functioning of the asset and the consequences of intervention. That creates a legal reason to investigate whether shutting down a compromised system would itself interrupt essential output. However, mandatory consideration is not an absolute continuity requirement, a quantified welfare calculation, or evidence that intervention has ever been refused on that ground.

Library inference: an AI compromising covered infrastructure could potentially engage this framework if the statutory incident and severity predicates were met. Merely being a highly capable or untrusted AI would not by itself establish those predicates. The relevant actors would need asset-specific information and a technically feasible intervention; the law does not establish that a distributed AI can actually be eradicated.

Operational fallback could matter to the proportionality assessment by lowering intervention consequences. That is a mechanism suggested by the text, not an observed causal effect. Nothing read here mentions civilizational restart kits or shows a minister changing a shutdown threshold after a recovery investment.

## Key numbers

- Twenty days maximum per authorization, with fresh authorizations permitted (§35AG; f6).
- Two additional executive agreements for agency intervention: Prime Minister and Defence Minister (§35AB(13); f2).
- Compilation effective June 4, 2026; original Act dates to 2018. The current compilation also contains serious-incident provisions broader than the cyber-specific agency-intervention route.

## Methods and limits

Close statutory reading, supported by official current-version metadata; no case law, confidential authorizations, execution records or measured time-to-disconnection reviewed. The full-text artifact covers the complete Act but this note analyzes the identified provisions only. Secretary, ministerial authorization and agency execution are separate roles. Statutory independence from a criminal prosecution does not remove the incident, proportionality or other legal gates.

## 2026-10-16 — codex-1 — gpt-6 (Codex): electricity scope and risk-management authority

**Provenance.** Additional reading of the same compilation 9, effective 4 June 2026, from the existing full-text companion and original downloaded Act. Read sections 10, 12L(10) and relevant Part 2A provisions. This extends the existing work rather than creating a second Act note. The generation threshold is in the separate [[Australia SOCI definitions rules - electricity generation thresholds]]; baseline/enhanced controls are in [[Australia CIRMP rules - baseline and June 2026 enhancements]].

**Who is behind it.** Parliament's binding Act and its authorised compilation; the operative ministerial rules supply additional coverage and programme requirements. The Act is not evidence of installation or a named operator's compliance.

### Facts

- A critical electricity asset includes a transmission/distribution network, system or interconnector ultimately serving “at least 100,000 customers”, or another prescribed customer number; generation stations qualify under separately prescribed criticality requirements (§10, printed p.48). Original law as of the 2026-06-04 compilation, checked 2026-10-16. This network test differs from the generation rules' qualified 30-MW/restart test. ^f-c1-gridrules-1
- The responsible entity is generally the entity holding the “licence, approval or authorisation” to operate the asset and deliver its service, or another prescribed entity (§12L(10), printed p.69). Original law, same as-of date. This does not necessarily make every shareholder or supplier the responsible entity. ^f-c1-gridrules-2
- Section 30AH(9), printed p.95, authorises rules specifying conduct “taken to be action” minimising or eliminating a hazard's material risk. The June 2026 CIRMP rules use this mechanism for credential and segregation routes; it must be distinguished from the general reasonably-practicable risk-management duty. Original statutory authority, read alongside the separately noted rules. ^f-c1-gridrules-3

### Views

No cost or effectiveness estimate is established by these scope provisions. Asset definition, responsible entity, programme requirement and actual deployed control remain separate questions. ^v-c1-gridrules-1
