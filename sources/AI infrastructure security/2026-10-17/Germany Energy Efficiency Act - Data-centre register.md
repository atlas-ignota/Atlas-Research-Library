---
type: "source"
kind: "legislation"
title: "Gesetz zur Steigerung der Energieeffizienz in Deutschland (Energieeffizienzgesetz – EnEfG)"
author: ["Bundestag"]
issued: "2023-11-13"
publisher: "Gesetze im Internet (BMJ/BfJ)"
link: "https://www.gesetze-im-internet.de/enefg/BJNR1350B0023.html"
accessed: "2026-10-17"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Data-centre registers, discovery and coverage"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Gesetz zur Steigerung der Energieeffizienz in Deutschland (Energieeffizienzgesetz – EnEfG)

## Provenance
Official EnEfG text, read §§3(24), 13–14, 19–21 and Annex 3; checked official guide for implementation. Full text: Germany Energy Efficiency Act - Data-centre register - Full text.

## Who is behind it
German federal statute. The legal portal identifies execution on 13 November 2023 and entry into force on 18 November 2023. A statutory information duty is not evidence every operator reports.

## Facts
- §3(24) defines covered data centres using "nicht redundanten elektrischen Nennanschlussleistung ab 300 Kilowatt": at least **300 kW non-redundant rated total electrical connection load**, including supporting infrastructure. Predominantly interconnecting network nodes are excepted. Original definition, as retrieved 2026-10-17. As of the identified edition (read 2026-10-17). ^f1
- §13(1) requires previous-calendar-year information "zu veröffentlichen und an den Bund zu übermitteln" by 31 March annually: publication and transmission are distinct duties. §14 stores these records and sends them to the European database. Original statute, as retrieved 2026-10-17. As of the identified edition (read 2026-10-17). ^f2
- Annex 3 identifies the facility, owner/operator, IT-load size class, "Postleitzahl, in der sich das Rechenzentrum befindet", floor area, rated IT load and total non-redundant connection load. It also requires electricity including self-generation, renewables, waste heat, processed/stored data and efficiency indicators. These are specified publication/transmission fields; Annex 3 does not enumerate street coordinates or AI model names. Original statute. As of the identified edition (read 2026-10-17). ^f3
- §20(2)(1) literally says first ≥500 kW submission "spätestens zum 15. Mai 2024". The guide later suspends this deadline until 15 August 2024; keep statutory and administrative dates separate. Original statutory date; later guidance in [[Guide to Germany data-centre register data points]]. As of the identified edition (read 2026-10-17). ^f4
- §20(2)(2) literally prints "200 Kilowatt bis unter 500 Kilowatt" with first deadline 1 July 2025, despite §3(24)'s 300 kW definition. The official implementation guide uses **300–<500 kW**. This note preserves the discrepancy instead of silently treating 200 kW as the operative coverage threshold. As of retrieved text. ^f5
- §21 excludes specified intelligence services, armed forces and "unmittelbar für Verteidigungszwecke betriebenen Einrichtungen oder Anlagen". Read those exceptions with §3's definition before claiming universal facility coverage. Original text, as of 2026-10-17 retrieval. ^f6

## Views
- No claim that the register detects intentionally non-reporting facilities; the statute prescribes registration information and fines (§19), not measured detection performance. ^v1

## Summary
Germany's national register covers a broader electrical-load class than the EU's 500 kW installed-IT scheme. Annex 3 combines identifiers, postal location, separate IT/total capacity and energy/water/heat indicators. Section 13 imposes publication as well as federal submission, while §14 provides transfer to the EU system. Thus the national duty cannot simply be replaced with the EU database's aggregate-public access description. The first statutory reporting year is 2024 for larger facilities; implementation guidance supplies an August 2024 deferral and a July 2025 start for 300–<500 kW facilities. The retrieved statute contains a literal 200 kW transitional line inconsistent with its 300 kW definition. The guide and public register description consistently use 300 kW. This is a reason to cite exact provision and edition when comparing schemes.

## Key numbers
- 300 kW total non-redundant electrical load; annual 31 March; larger-facility first statutory 15 May 2024; smaller-band 1 July 2025 (§§3,13,20).

## Methods and limits
Selected provisions read in the full official enactment. Pending 2026 amendments are not treated as enacted. Neither an operational census nor a public-portal completeness test was performed.
