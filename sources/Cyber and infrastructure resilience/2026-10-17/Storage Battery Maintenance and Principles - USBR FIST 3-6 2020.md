---
type: "source"
kind: "report"
title: "Storage Battery Maintenance and Principles"
author: ["Bureau of Reclamation"]
issued: "2020"
publisher: "U.S. Department of the Interior, Bureau of Reclamation"
link: "https://www.usbr.gov/power/data/fist/fist3_6/fist3-6.pdf"
report-number: "FIST 3-6; April 2020 minor revision"
tier: 1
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

# Storage Battery Maintenance and Principles

## Provenance
Bureau of Reclamation FIST 3-6, April 2020 minor revision, approved April 24, 2020. Read cover/disclaimer and station-DC protection, battery isolation and ground-monitor sections, printed pp.89–98. Found through government battery-maintenance guidance. Full document fetched and verified, but no library full text made: the disclaimer calls it "general information for internal use only" by Reclamation O&M staff, despite its public/NTIS distribution route.

## Who is behind it
Federal hydropower owner/operator engineering guidance, prepared by a regional FIST team and the Hydropower Diagnostics and SCADA group. Practical authority for Reclamation plants; not an incident investigation or a universal utility design requirement. The cover states that required periodicity is governed by FIST 4-1B. The document does not endorse its commercial examples.

## Facts
- With the station battery isolated, a charger may support standing loads but "Chargers have no inherent energy storage." In the illustrative switchyard-fault/AC-loss case, "Generator breakers would be unable to clear the fault" (Battery Isolation, p.93). Original engineering scenario, April 2020 edition, read 2026-10-17; not a reported accident. ^f1
- A second ground in an otherwise ungrounded DC system can collapse the battery bus voltage so that "protective relays and trip coils might not work" (§9.0, p.95). The first low-resistance ground generally does not itself trip the DC overcurrent device. Original mechanism description, same edition. ^f2
- A low-resistance ground can also "inadvertently energize a relay coil or prevent an energized coil from dropping out" (p.96). Original engineering description: DC faults may produce false action or inhibit intended action, not only remove all supply. ^f3
- "Annually verify correct operation of the DC ground monitor by manually checking the DC system with a voltage meter" (§9.2, p.98). Original agency guidance in this edition, with required periodicity controlled by FIST 4-1B; not a NERC PRC-005 interval. ^f4

## Views
- Reclamation recommends an adequately sized temporary battery connected before isolation of the main station battery (pp.93–94). Its reasoning is simultaneous loss of AC charging supply and essential protection/control power; a working charger alone does not provide stored backup energy. ^v1
- Reclamation prefers continuous ground monitoring and prompt correction of low-resistance grounds, with manual checks of monitoring performance (pp.95–98). Confidence is practical engineering guidance, without a quantified probability model. ^v2

## Summary
FIST 3-6 connects maintenance actions to the complete DC protection path. Station batteries supply protection relays, breaker trip coils and control functions when AC-derived charger output disappears. Leaving a charger on line during battery maintenance can preserve ordinary DC loads while silently losing the stored-energy function needed during an AC fault. The manual's damaged-generator example is explicitly a scenario explaining that dependency, rather than a documented historical event.

The grounding discussion distinguishes another pair of outcomes. An ungrounded station DC system can continue operating with one ground, which is part of its reliability rationale. A second ground can produce substantial current, loss of coordination and bus voltage collapse. Grounded paths can also energize unintended relay circuits or hold a coil energized, causing incorrect operation without total DC loss. Which effect appears depends on the circuit and ground locations.

The manual therefore recommends preserving a backup battery during isolation, coordinating DC distribution protection and monitoring grounds. It also calls for manually verifying the ground monitor rather than assuming an installed indicator is correct. It supplies mechanisms and an operating practice, not a software interface inventory: whether a charger or monitor has network-controlled settings must come from the exact equipment documentation.

The document belongs beside the NERC DC-loss and DC-transient field lessons. It explains how failures can defeat local and backup tripping and why a false trip is a distinct possibility. It does not establish current national practice, failure frequency, battery autonomy at a particular station or deliberate manipulation.

## Key numbers
- Annual ground-monitor check appears in this edition (§9.2, p.98; f4), with maintenance schedule controlled separately. No source population, event rate or universal battery duration adopted.

## Methods and limits
Selected engineering sections read, not a full audit of every battery chemistry/test procedure. The manual's low-voltage examples are conditional and are not a universal alarm-setting recommendation. No laboratory cyber test or incident established.
