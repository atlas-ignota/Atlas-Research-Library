---
type: "source"
accessed: 2026-10-12
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid protection redundancy and common-cause dependencies","Software-independent grid protection"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "Australian Energy Regulator v Callide Power Trading Pty Ltd [2025] FCA 32"
author: ["Federal Court of Australia"]
issued: 2025-02-04
publisher: "Federal Court of Australia"
link: "https://www.judgments.fedcourt.gov.au/judgments/Judgments/fca/single/2025/2025fca0032"
report-number: "[2025] FCA 32; QUD 61 of 2024"
tier: 1
bib: "page"
---

# Australian Energy Regulator v Callide Power Trading Pty Ltd [2025] FCA 32

**Provenance.** Judgment by Derrington J; read agreed-facts electrical-system and incident sections, plus restoration caveat. Found through CS Energy's public Callide investigation and AER's penalty announcement.

**Who is behind it.** Court recording facts agreed by regulator and defendant; strong incident evidence, not an adversarial engineering trial.

## Facts
- Loss of DC meant "the Callide C4 protection systems failed to operate" (agreed facts 55, reproduced within judgment paragraph 65). Original agreed account of May 25, 2021. ^f1
- Following operation without lubrication/cooling, "the rotor shaft to tear apart at nine locations" describes the physical outcome (agreed facts 61). Generator and transformer were destroyed (66). ^f2

## Views
- Library inference: independent trips must include final power and safe rundown auxiliaries. This was not a cyber incident. ^v1

## Summary
Station-power loss simultaneously removed protective action and machine support while the unit remained grid-connected. The case establishes lasting physical damage beyond overspeed and warns against treating redundant relay logic as an independent protective chain. Cyber reachability of the analogous switches or auxiliary controls remains a separate site question.

## Key numbers
- Nine shaft breaks: f2.
- Damage-related unavailability: May 25, 2021 to approximately May 1, 2023 (judgment 5/67); later continued outage had unrelated causes.

## Methods and limits
Agreed facts, not independent destructive testing. Do not attribute the whole later outage to this damage.
