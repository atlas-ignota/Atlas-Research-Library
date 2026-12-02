---
type: source
kind: standard
title: "Form DOE-417: Electric Emergency Incident and Disturbance Report, with instructions"
author: ["U.S. Department of Energy"]
publisher: "U.S. Department of Energy"
link: "https://doe417.energy.gov/files/DOE-417_Form.pdf"
report-number: "OMB 1901-0288; approval expires 2027-05-31"
tier: 1
accessed: 2026-10-14
areas: ["Cyber and infrastructure resilience"]
topics: ["US frontier AI incident-reporting implementation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# DOE-417 — physical attack and suspicious activity reporting

**Provenance.** Current DOE-hosted form plus its [instructions](https://doe417.energy.gov/files/DOE417_Form_Instructions.pdf), found through the official reporting portal. Parent read form thresholds; parallel reader read scope, timing and instructions. Neither document states a publication date. OMB expiry is not an issue date. The complete form-and-instructions conversion is linked below.

**Who is behind it.** DOE's mandatory emergency-reporting instrument, citing Public Law 93-275. Primary reporting instructions, not an incident-validation study. Publicly released incident records need not expose all security-sensitive detail.

## Facts

- A “Physical attack” causing major interruption or impacts to critical infrastructure/operations requires an Emergency Alert within one hour (form p. 1, criterion 1). Original requirement, checked October 14, 2026. ^f1
- Physical attacks with potential adequacy/reliability impact, or “vandalism” targeting security-system components, require a six-hour Normal Report when emergency criteria are absent (p. 1, criterion 10). Original requirement, same date. ^f2
- Intentional/suspected intentional damage, physical threats and “suspicious device or activity at its Facility” can require a System Report even without a major outage (p. 2, criteria 16–18). Absent faster criteria, deadline is the later of 24 hours after recognition or next business day, ending 4 p.m. local. Original requirement, same date. ^f3
- The cause checklist includes “Arson” and “Aircraft or Unmanned Aerial System (UAS)” (p. 3, event-type/cause list). Original form categories, same date; a checked category does not independently establish hostile intent. ^f4
- Updates/final information are due within “72 hours” (p. 1 response instructions; instructions p. 3). The instructions permit interim updating when information remains incomplete. Original requirements, same date. ^f5

## Views

- DOE uses graduated reporting urgency to obtain situational awareness; no claim that filing prevents an attack or ensures restoration is made in the portions read. ^v1

## Summary

DOE-417 covers physical security at more than the critical transmission sites selected under CIP-014. Reporting duties depend on the event and the responsible entity, rather than only on whether a transformer is on a particular physical-protection list. The instructions address utilities, balancing authorities, reliability coordinators and specified generating entities, with exceptions and coordination provisions.

For this question, the central distinction is severity. A physical attack with major operational effects requires rapid emergency reporting. A potentially reliability-affecting attack or security-system vandalism follows a six-hour pathway when the faster criteria are absent. Intentional damage, threats and suspicious devices/activity can remain reportable on the System Report pathway without a large customer outage.

The form explicitly has arson and UAS cause categories. **Library inference:** these make targeted retrieval possible, but public records still require interpretation. A drone-related report may describe suspicious activity rather than a completed strike. An arson classification does not itself establish an LPT loss, actor attribution or service-restoration interval.

Reporting plans should map each incident to all applicable criteria and recipients, then use the fastest applicable deadline. Utilities also need to distinguish providing information through a balancing authority from their own filing obligations. DOE notes that its form can meet NERC submittal requirements, but that does not imply delivery to DOE automatically reaches every recipient in a NERC operating plan.

These reports are a promising research source for frequency and effects, provided categories, reporting changes and duplicate descriptions are checked before counting attacks.

## Key numbers

| Physical-event class | Deadline | Location |
|---|---|---|
| Major interruption/critical-infrastructure or operational impact | 1 hour | p. 1, criterion 1; f1 |
| Potential adequacy/reliability impact or security-component vandalism, no emergency criterion | 6 hours | p. 1, criterion 10; f2 |
| Intentional damage/threat/suspicious device or activity, no faster criterion | Later of 24 hours after recognition or next business day, 4 p.m. local | p. 2, criteria 16–18; f3 |
| Update/final information | Within 72 hours, interim update possible | response instructions; f5 |

## Methods and limits

Mandatory form and instructions, not legal advice for a specific utility. Exceptions, BA coordination and regional/state obligations must be checked against the entity. Approval expires May 31, 2027; this note records the edition served October 14, 2026.

## 2026-10-16 — codex-2 — gpt-6 (Codex)

**Provenance.** Fresh helper downloads of the same current DOE form and separate instructions, checked October 16, 2026; OMB approval expires May 31, 2027. This addition reads cyber thresholds, definitions and recipient fields. No publication date is inferred from expiry.

### Facts
- Current criteria 2 and 3 distinguish a capitalized Reportable Cyber Security Incident from another cyber event interrupting electrical-system operations; either invokes the one-hour Emergency Alert path (form p.1). Criterion 11 covers potential adequacy/reliability impact on the six-hour path absent faster criteria. Exact category fragment: "Reportable Cyber Security Incident". Original form requirements, current accessed edition. ^f-c2-20261016-1
- Criterion 14 is attempted compromise of high/medium BCS or associated EACMS, due by end next calendar day after determination if no faster criterion applies (p.1). Current reporting path, not proof every attempt at every utility is covered. ^f-c2-20261016-2
- Instructions define a cyber event as disruption of the electrical or communications system caused by "unauthorized access" (definitions). Form cause choices separately identify IT and OT. All loss-of-monitoring/control reports are therefore not automatically malicious cyberattacks. Original definition, same accessed edition. ^f-c2-20261016-3
- Form Schedule 2 recipient-approval fields separately select NERC, E-ISAC and CISA; DOE states it is not responsible for receipt of forwarded emails (form p.4). Filing with DOE alone cannot be assumed to populate all NERC/E-ISAC reporting channels. ^f-c2-20261016-4

### Historical comparison and limits
The March 2019 sPower form used a different layout: actual cyber interruption was criterion 2 and potential cyber impact criterion 10. The current form has separate capitalized Reportable, other-interruption and attempt paths. First observed annual-file appearance is not asserted as a legal effective date. The CIP-008-6 U.S. effective-date change is independently established as January 1, 2021; the precise effective dates of each DOE form revision remain to be reconstructed from OMB records. See [[DOE-417 annual summaries - Cyber report counts 2002-2025]] for raw rows and category-specific counts.
