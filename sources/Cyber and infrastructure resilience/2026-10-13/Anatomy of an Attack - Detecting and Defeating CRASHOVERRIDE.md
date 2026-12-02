---
type: source
kind: paper
title: "VB2018 paper: Anatomy of an attack: detecting and defeating CRASHOVERRIDE"
author: ["Slowik, Joe"]
issued: 2018
publisher: "Virus Bulletin"
link: "https://www.virusbulletin.com/virusbulletin/2019/03/vb2018-paper-anatomy-attack-detecting-and-defeating-crashoverride/"
accessed: 2026-10-13
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Manual grid operation and restoration"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
full-text-checked: 2026-10-13
---

# VB2018 paper: Anatomy of an attack: detecting and defeating CRASHOVERRIDE

**Provenance.** Original author's VB2018 paper; March 2019 web edition read, including restoration modules and mitigation.

**Who is behind it.** Dragos industrial-security researcher; vendor benefits from monitoring recommendations. Uses recovered artifacts and logs; acknowledges gaps.

## Facts

- The wiper removes operational files to "impede recovery and system restoration" (Wiper module). Original analysis of December 2016 malware; configurations/backups require independent preservation. ^f1
- Deployed protection-device denial code was "effectively useless for the attack" (Impeding recovery). Original forensic/code analysis, 2018; attempted capability did not demonstrate successful relay disabling. ^f2

## Views

- Slowik recommends correlating authentication, cross-network file movement and critical-host changes (Context and mitigation); qualitative reasoning from the attack. ^v1

## Summary

The recovery target included both operating-system availability and engineering configurations. An intact boot image alone could not reconstruct deleted SCADA state.

## Key numbers

- A two-hour wiper timer appears in analyzed samples (Wiper module); code timing, not measured restoration delay.

## Methods and limits

Partial recovered artifacts and reverse engineering; no independently published counterfactual recovery duration. Do not infer physical equipment damage from code capability.
