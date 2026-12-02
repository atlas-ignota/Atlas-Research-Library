---
type: source
kind: report
title: "NSA and CISA Recommend Immediate Actions to Reduce Exposure Across all Operational Technologies and Control Systems"
author: ["National Security Agency", "Cybersecurity and Infrastructure Security Agency"]
issued: 2020-07
publisher: "NSA and CISA"
link: "https://media.defense.gov/2020/Jul/23/2002462846/-1/-1/0/OT_ADVISORY-DUAL-OFFICIAL-20200722.PDF"
report-number: "U/OO/154383-20; PP-20-0622; Rev 1.0"
accessed: 2026-10-17
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial remote access and isolation boundaries"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# NSA and CISA Recommend Immediate Actions to Reduce Exposure Across all Operational Technologies and Control Systems

**Provenance.** Read all five official PDF pages, found through ASD's references and CISA searches. Document dates itself July2020; host path is July23. Web fetch failed, but fetch-source retrieved the actual advisory.

**Who is behind it.** US national-security and civilian cyber-defense agencies, addressing defense and civilian critical infrastructure. Their operational observations are anonymized. Institutional guidance is stronger evidence of recommended practice than of operator adoption.

## Facts

- Resilience-plan guidance says "Immediately disconnect systems from the Internet" where connectivity is unnecessary for safe/reliable operations, with compensating controls otherwise (p.2). As of July2020; original recommendation, not an issued shutdown order or measured utility action. ^f1
- Agencies instruct operators to plan manual operation if ICS becomes unavailable or must be deactivated because of "hostile takeover" (p.2). Same date; original guidance for adversarial control, not merely equipment failure. ^f2
- Exercise guidance calls for identifying "who has the authority" to make key decisions and including a scenario in which controls oppose safe operation (p.2). Same date; original exercise recommendation, not a reported exercise result. ^f3
- Monitoring guidance recommends preventing controllers from remaining in "remote program mode" where possible (p.4). Same date; original controller-programming guidance. This does not say a controller's RUN mode prevents all remote actuation. ^f4

## Views

- NSA/CISA argue that legitimate remote operation, monitoring and outsourced maintenance expand exploitable paths. They recommend shrinking exposure while preserving essential functionality, mapping actual dependencies and preparing protected firmware/configuration backups (pp.1–4). No measured effect size or confidence interval. ^v1

## Summary

This advisory provides a direct US-government basis for immediately removing unnecessary internet connectivity and rehearsing manual operation under hostile control. It carefully conditions disconnection on safe and reliable operation; it does not require every geographically distributed OT link to be severed. Network maps, inventories and external-connection catalogues make the recommendation actionable, while defined decision authority and tabletop participation address organizational delays.

Its controller-mode advice is narrower than a universal local-control switch. Preventing remote programming, stopping remote operator commands and physically opening a command circuit are distinct mechanisms. The advisory establishes no utility isolation duration, nationwide completion date, staff requirement or visibility-loss measurement.

## Key numbers

- Five-page advisory; no quantified isolation-response benchmark.

## Methods and limits

Official threat-informed guidance. The Ukraine2015 example motivates planning; it is not an independent new incident investigation. Compensating controls and connectivity dependencies remain site-specific.
