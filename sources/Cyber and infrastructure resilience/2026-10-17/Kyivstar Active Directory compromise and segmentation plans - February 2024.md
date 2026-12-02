---
type: source
kind: article
title: "CEO of Ukraine's largest telecom operator describes Russian cyberattack that wiped thousands of computers"
author: ["Antoniuk, Daryna"]
issued: 2024-02-09
publisher: "The Record from Recorded Future News"
link: "https://therecord.media/kyivstar-ceo-on-russian-cyberattack-telecom"
accessed: 2026-10-17
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Kyivstar cyberattack, recovery and dependent services"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# CEO of Ukraine's largest telecom operator describes Russian cyberattack that wiped thousands of computers

**Provenance.** Reporter's firsthand conference questions to Kyivstar CEO Oleksandr Komarov and SBU's Illia Vitiuk; found while following the January interview. Actual helper article read.

**Who is behind it.** Ukrainian cybersecurity reporter at a publication owned by threat-intelligence vendor Recorded Future. Operator and security-service explanations are attributed, not independent forensic findings.

## Facts

- Komarov describes likely account compromise, privilege escalation and "control over Active Directory" (opening Q&A). Original CEO account as of 9 February 2024; initial access remains qualified. ^f1
- The report says the physical-equipment attack "failed" after virtual servers were wiped (attack-wave paragraphs). As of 9 February; original operator explanation credits disconnection, interference between waves and vendor diversity. ^f2

## Views

- Komarov says, "We had segmentation in place before, but now we're looking to implement micro-segmentation" (Lessons learned). This is a plan, not completion evidence. ^v1
- Vitiuk judges insider involvement unlikely from observed privilege escalation, while investigation continues. Komarov's zero-day-wiper explanation and months-long physical-repair counterfactual lack technical validation here. ^v2

## Summary

The interview locates failure in identity control and internal centralization. It distinguishes successful virtual destruction from a thwarted physical wave, with microsegmentation proposed to constrain lateral movement.

## Key numbers

- The physical-damage counterfactual uses nearly100,000 transceiver stations. Unverified equipment count; not a count actually destroyed.

## Methods and limits

Named interviews, no malware sample or recovery audit. Counterfactual repair duration is not observed outage duration.
