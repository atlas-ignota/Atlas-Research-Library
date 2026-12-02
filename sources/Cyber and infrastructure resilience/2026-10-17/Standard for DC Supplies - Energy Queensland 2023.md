---
type: "source"
kind: "standard"
title: "Standard for DC Supplies"
author: ["Energy Queensland"]
issued: "2023-12-15"
publisher: "Energy Queensland"
link: "https://swp.energex.com.au/upload/technical_documents/20240108_103406_9823572.pdf"
report-number: "STNW3022; Release 5; Doc ID 3062917"
tier: 2
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid protection redundancy and common-cause dependencies"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Standard for DC Supplies

## Provenance
Energy Queensland substation engineering standard STNW3022, Release 5, December 15, 2023. Read general requirements, redundancy/segregation discussion, monitoring/cyber requirements and Annexes E/G from the official utility PDF. Found through station-DC design searches. Not a NERC standard or a current installation census.

## Who is behind it
Energy Queensland's substation standards organization defines construction requirements for its Ergon/Energex infrastructure. The named certification is by John Lansley, Manager Substation Standards. High authority for its own design and operational experience; annexes summarize internal incident/FMEA work without releasing underlying records. The cover limits use of its construction designs to Energy Queensland assets.

## Facts
- "Online condition monitoring that is remotely monitored via SCADA shall be utilised on DC Supplies." (§4.2, p.13). Original utility design requirement in the 2023 edition, read 2026-10-17; does not establish compliance of every installed station. ^f1
- Remote monitoring outputs may be voltage-free contacts or serial DNP3/IEC 61850, with user-configurable DNP3 alarm mapping preferred (§5.11, pp.26–27). Exact requirement heading: "Cyber Requirements". Devices able to connect to EQL networks must satisfy its cybersecurity requirements. Original utility standard, not proof that every charger exposes all controls. ^f2
- Annex G's 2023 retrospective review estimates loss of protection schemes from DC failures: "For EQL approx. 5-6 per year." (G1.1, p.79). Original utility review across mixed DC-component/system events, not a measured national failure rate or number of damaged substations. ^f3
- The same annex names Glenmore 1998 as DC failure coinciding with a network fault and prolonged clearing/damage. It describes Ergon 2017 loss of DC to one relay plus absent upstream backup causing conductor damage, and an Energex 2017 case where backup cleared without massive plant failure (p.79). Exact account fragment: "a loss of DC to a single protection relay". Utility retrospective, not the original event investigations; occurrence years are those the standard reports. ^f4
- Annex E labels an automatic loss-of-DC de-energization option undeveloped: "This has not been outworked". Its anticipated features include remote disable/enable: "Can be enabled and disabled locally and remotely." (p.76). Original informative proposal as of 2023-12-15, not deployed protection or a mandatory implemented scheme. ^f5

## Views
- EQL prefers independent DC supplies and designs that preserve protection/control during maintenance, supported by its 2023 FMEA and incident review (Annex G, pp.79–82). It notes distributed-generation changes can erode upstream non-unit backup. These are utility judgments; the underlying FMEA and contemporary validation were not available in this reading. ^v1
- Library inference: Annex E cannot count as software-independent backup. Even its proposed remote enable/disable and SCADA fallback need distinct authority/power-path review; the standard itself says it is not yet developed. ^v2

## Summary
This is the strongest utility DC architecture source found in the search. It spans batteries, chargers, DC switchboards, isolation, redundancy, segregation, monitoring and the supply to communications equipment. It requires remote condition monitoring and specifies an interface to SCADA while placing network-capable equipment under EQL cyber requirements. It also discusses when communications may share station DC through converters or need dedicated supplies, showing that signalling and power independence can intersect.

The informative rationale makes an unusual connection between design rules and field experience. EQL's review estimates several losses of protection schemes each year and distinguishes those events from customer outages and rarer faults with consequential plant damage. Its retrospective examples include both unsuccessful backup and successful backup. A lost DC component need not disable an entire station, while a station-wide failure or an isolated unpowered relay without adequate remote backup can extend fault duration severely.

The document also describes a proposed automatic de-energization alternative to duplicate DC supplies. That annex is explicitly undeveloped. It anticipates local trips followed by remote-end trips, SCADA support and local/remote enablement, so it must not be counted as an existing independent physical safeguard.

The source supports asking detailed questions about common boards, battery strings, alarms, converters and maintenance switching. It does not establish software independence, current compliance, the cause of every DC failure or population-normalized rates. Its row-specific redundancy/autonomy tables were not adopted as numerical findings because extraction alignment was not visually verified.

## Key numbers
- Approximate 5–6 annual EQL loss-of-protection-scheme events in the utility's retrospective review (p.79; f3); different endpoint from damaged assets or customer outages.
- 1998 Glenmore and two 2017 utility examples are retrospective accounts (p.79; f4), not three independently obtained investigation reports.

## Methods and limits
Utility normative design sections plus informative proposals/retrospective evidence; kept separate above. No hostility test or fleet census. Annex E and some suggested future design options are not demonstrated installed systems. Table 4's flattened output was not used to assign per-station redundancy counts.
