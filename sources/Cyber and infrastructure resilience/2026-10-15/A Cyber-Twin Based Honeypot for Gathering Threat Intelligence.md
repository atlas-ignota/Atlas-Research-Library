---
type: source
kind: paper
title: "A Cyber-Twin Based Honeypot for Gathering Threat Intelligence"
author: ["Umer, Muhammad Azmi","Xuna, Zhan","Aung, Yan Lin","Mathur, Aditya P.","Zhou, Jianying"]
issued: 2025-09-11
publisher: "arXiv"
link: "https://arxiv.org/abs/2509.09222"
doi: "10.1145/3806008.3811698"
arxiv: "2509.09222"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["ICS honeypot realism and detection"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# A Cyber-Twin Based Honeypot for Gathering Threat Intelligence

**Provenance.** Read arXiv v1, found while checking supposedly operational water decoys. Bibliography verified by the arXiv helper. The arXiv record links the 2026 SaT-CPS proceedings version (DOI above), titled with the additional words “of Critical Infrastructure”; that edition was not read. One work, no separate journal/proceedings note.

**Who is behind it.** Singapore University of Technology and Design and University of Derby researchers built and evaluated their system. Singapore NRF partially funded it under award NRFNCR25-NSOE05-0001 (Acknowledgement). No independent deployment validation.

## Facts

- Internet exposure "remained live for 9-days", with "11 successful logins" (§I). Original experiment reported in 2025; not a multi-year honeypot deployment. ^f1
- The underlying twin had "been in use since 2021" (§III), for research/education. Original author statement; this duration belongs to the twin, not public attacker exposure. ^f2

- The modeled six-stage plant had "68 sensors and actuators" (§III), and the negotiated ransom demand became "3750 USD" (§V-C). Original experiment account; the demand is not a payment or operating cost. ^f3

## Views

- The authors interpret the architecture and isolated backups as limiting attacker damage (§VI). General protection effectiveness beyond this episode is not quantified. ^v1

## Summary

A weakly protected remote workstation exposed an HMI for a water-plant cyber twin. Researchers observed Makop ransomware on that workstation; the separate twin host was not directly compromised. They negotiated a reduced demand but do not report a ransom payment.

## Key numbers

- Nine days / 11 successful logins: §I.
- Twin models six stages and 68 sensors/actuators: §III.
- $3,750 reduced demand: §V-C; **not a deployment cost**.

## Methods and limits

This is short internet research, not continuous monitoring inside an operating utility. The physical plant is unnamed. No dates delimiting the nine days, operational spending, AI attribution or first warning of a real plant intrusion are established. Individual interpretations of malware behavior are hypotheses rather than validated actor intent.
