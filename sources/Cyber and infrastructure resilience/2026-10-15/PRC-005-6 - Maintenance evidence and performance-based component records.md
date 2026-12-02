---
type: source
kind: standard
title: "PRC-005-6 — Protection System, Automatic Reclosing, and Sudden Pressure Relaying Maintenance"
author: ["North American Electric Reliability Corporation"]
issued: 2015
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/globalassets/standards/reliability-standards/prc/prc-005-6.pdf"
report-number: "PRC-005-6"
accessed: 2026-10-15
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Software-independent grid protection"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# PRC-005-6 — Maintenance evidence and performance-based component records

## Provenance

Original NERC standard; read applicability, definitions, R1–R5/measures, retention, version history and Attachment A. Found through the current NERC standards list and ReliabilityFirst's maintenance-table resource. The document records Board adoption November 5 and FERC approval December 18, 2015 (p.16). No DOI/arXiv ID. Full text linked above.

## Who is behind it

NERC's enforceable maintenance specification for applicable transmission owners, generator owners and distribution providers. It defines evidence and sampling rules; it does not measure fleet performance or demonstrate cyber independence.

## Facts

- R3/M3 requires time-based maintenance and permits evidence including "dated maintenance records" (p.5). Original requirement in the retrieved standard, as of 2026-10-15. ^f1
- R5 requires owners to "demonstrate efforts to correct" unresolved maintenance issues; M5 accepts orders, invoices and schedules among the evidence (p.5). Original requirement, same as-of date; efforts are not necessarily completed correction. ^f2
- Attachment A specifies "minimum Segment population of 60 Components", initial results for at least 30 components, annual maintenance of the greater of 5% or three components, and a 4% countable-event criterion (p.40). Original maintenance-program rules, same date; not observed national failure rates. ^f3
- The Countable Event definition excludes "software errors" and several application/settings/design causes (p.3). Original scope definition, same date; the performance-based measure cannot capture every cyber-relevant defect. ^f4

## Views

- Library inference: the useful precedent is a component inventory tied to dated activity and results. Reusing its event definition for cyber survivability would omit important failures. ^v1

## Summary

PRC-005 requires implemented maintenance, with dated evidence retained for compliance review. Records can identify the component and work actually performed. Performance-based programs additionally require defined component cohorts and repeated analysis, offering a stronger measurement model than a general preparedness declaration.

This standard itself does not specify a recurring national installation return or public coverage table. Its compliance section lists audits, self-certification, spot checks, investigations, self-reporting and complaints. Retention depends on maintenance and audit intervals; unresolved issues, including resolved ones since the last audit, must remain documented (pp.6–7).

Library inference: a new standard could reuse the work-record discipline while adding compulsory actual-completion fields, outcome tests and publication duties. Its success measure should include programmable bypass, shared DC/control paths and configuration failures, rather than inherit the narrow countable-event exclusions.

## Key numbers

- 60-component minimum cohort; 30 initially maintained; annual greater of 5%/three; 4% criterion, Attachment A p.40 (f3). These are prescribed thresholds, not published achievements.

## Methods and limits

Normative requirements and retained evidence, not a national survey. No universal commissioned-protection count follows from an audit or a maintenance-program requirement. Maintenance-table intervals were archived but not individually evaluated for all equipment classes in this reading. See [[PRC-005 Supplementary Reference and FAQ - NERC]] for the separate historical survey.

## Redundancy and hostile-control interpretation — 2026-10-15, codex-2, gpt-6 (Codex)

**Provenance.** Reread original PRC-005-6 applicability, definitions and R1–R5 in this session from downloads/6f0fc2d9d81b7a98.txt. This annotation does not reread every maintenance table.

- The standard includes a pressure trip's associated circuitry and defines the physical fault-pressure device as a "mechanical relay or device" (definition, p.3). Original standard; as read 2026-10-15. A mechanical sensor alone therefore does not describe the complete maintained trip system. ^f-c2-20261015-1
- R1–R5 establish and implement maintenance programs and address unresolved issues (pp.4–5); no manufacturer-diversity requirement appears in these requirements. Original standard, same access date. Exact purpose fragment: "kept in working order" (p.1). ^f-c2-20261015-2
- Library inference: PRC-005's maintenance framework can support records for a reused independent channel, but ordinary maintenance compliance and its software-error-excluding event definition do not establish survival under hostile digital administration. See [[TPL-001-5.1 - Protection single points of failure]], [[PRC-027-1 - Protection settings coordination]] and [[PJM Manual 07 - Protection Standards Revision 5]] for distinct planning, settings and architecture provisions. ^v-c2-20261015-1

## Station DC and protection communications — 2026-10-17, codex-2, gpt-6 (Codex)

**Provenance.** Reread the original NERC PRC-005-6 PDF, R1/R3 and Tables 1-2, 1-4(a)–(f), 1-5 and 2. Compared the original helper text with a separate page-layout extraction to check row/column alignment, especially the separate four-month and six-year rows on p.19. The current [NERC PRC catalogue](https://prod.nerc.com/standards/reliability-standards/prc) lists PRC-005-6 as mandatory subject to enforcement. This addition records maintenance requirements, not compliance or demonstrated survival under hostile software.

### Facts
- R1.1 requires all station-supply batteries in a time-based maintenance program: "shall be included in a time-based program" (p.4). Original standard, read 2026-10-17; this differs from discretionary performance-based component sampling. ^f-c2-20261017-dc1
- Unmonitored protection communications require a functional verification at a maximum four calendar months, plus performance and essential I/O checks at six calendar years. The exact activity is "Verify that the communications system is functional." (Table 1-2, p.19). Presence/function monitoring plus failure alarming permits twelve-year performance/I/O intervals; continuous performance monitoring with qualifying I/O monitoring leaves twelve-year verification of only unmonitored I/O. Original normative intervals, same as-of date; presence monitoring is not the same as monitoring every performance parameter. ^f-c2-20261017-comm1
- For VLA supplies without corresponding monitoring attributes, Table 1-4(a) requires voltage/electrolyte/ground checks at four months, float-voltage/continuity/connection-resistance and condition checks at eighteen months, and a performance-verification choice: eighteen-month measurements against baseline or a six-year capacity test (pp.21–22). Exact battery path fragment: "Float voltage of battery charger". VRLA and NiCad have different schedules (Tables 1-4(b)/(c), pp.23–26); do not apply the VLA interval to every chemistry. Original standard, same as-of date. ^f-c2-20261017-dc2
- Qualifying DC monitoring can remove the corresponding listed periodic activity: "No periodic maintenance specified" (Table 1-4(f), p.29). Categories include high/low voltage, every-cell electrolyte, ground, float voltage, string continuity, connections and qualifying cell-performance monitoring. Original standard, same as-of date; the exclusion is attribute/activity-specific, not a blanket exemption from all battery or protection maintenance. ^f-c2-20261017-dc3
- Alarm-path conditions support these concessions. Alarms must be "reported within 24 hours of detection" to a location able to initiate correction (Table 2, p.31). An otherwise unmonitored path requires twelve-year verification; a path whose own failures are alarmed within twenty-four hours has no specified periodic maintenance. Original normative alarm attributes, same date; neither condition guarantees an operator can intervene before an online DC collapse. ^f-c2-20261017-alarm1
- Trip coils and in-path electromechanical lockouts retain six-year functional/electrical verification "regardless of any monitoring of the control circuitry" (Table 1-5, p.30). Original standard, same date. A monitored control-path exemption therefore does not eliminate these distinct actuator requirements. ^f-c2-20261017-trip1

### Views and limits
- Library inference: monitoring can become a dependency in the maintenance assurance case, so identify its power, software settings and complete reporting path. The standard does not demonstrate that the monitor is independent of the charger, relay or DC supply being monitored. ^v-c2-20261017-1
- These are maximum maintenance intervals and required evidence for the applicable systems, not measured failure rates, mandatory twin batteries/channels, a guaranteed fault-clearance time, or a cybersecurity qualification. The earlier exclusion of software/application errors from Countable Events remains relevant. ^v-c2-20261017-2

**Related readings.** [[Storage Battery Maintenance and Principles - USBR FIST 3-6 2020]], [[Standard for DC Supplies - Energy Queensland 2023]], [[HindleHealth Plus Battery Monitor - HindlePower 2026]], [[Ethernet Circuits Applied to Teleprotection - IEEE PSRC H32 2020]].
