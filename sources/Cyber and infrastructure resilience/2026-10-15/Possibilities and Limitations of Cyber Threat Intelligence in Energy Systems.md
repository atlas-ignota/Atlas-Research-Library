---
type: source
kind: paper
title: "Possibilities and Limitations of Cyber Threat Intelligence in Energy Systems"
author: ["Krasznay, Csaba","Gyebnár, Gergő"]
issued: 2021-05-25
publisher: "2021 13th International Conference on Cyber Conflict (CyCon)"
link: "https://doi.org/10.23919/CYCON51939.2021.9468289"
doi: "10.23919/cycon51939.2021.9468289"
accessed: 2026-10-15
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Utility deception deployments and operating capacity"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Possibilities and Limitations of Cyber Threat Intelligence in Energy Systems

**Provenance.** Deployment account by participants in Hungary's energy threat-intelligence programme, found through ISAC searches; full paper read. Publisher and university repository copies are versions of this work. Bibliography verified by the DOI helper; author diacritics follow the PDF byline.

**Who is behind it.** Krasznay led the National University of Public Service's cybersecurity institute; Gyebnár worked at Black Cell. Both advocate sector-specific intelligence sharing. This is an implementer evaluation, without independent traffic validation.

## Facts

- Hungary's regulator established its energy E-ISAC in 2018; the authors' sensors were "up and running since 2018" (§§1–3, pp.175–177). Original account as of 2020; sensor numbers fell to 36 then exceeded 100 again (§2, p.176). This is **not US NERC E-ISAC**. ^f1
- Table I totals "172 840" ICS interactions, November 1, 2019–December 4, 2020 (p.178). Original measurement; mass scans were filtered, but humans and bots were not distinguished. ^f2

## Views

- The authors recommend realistic hosting, continuous geographically distributed collection, and shared sector feeds; their initial cloud deployment was too recognizable (§2). Confidence is not quantified. ^v1

## Summary

A medium-interaction network emulated Modbus, S7comm and IEC104. Sensor numbers fell to 36 after an unsuccessful initial deployment, then exceeded 100 again. Reported behavior includes S7 variable modification and IEC104 flooding (§3, p.179). These are decoy observations, not verified compromises of operating utilities.

## Key numbers

- More than 100 sensors; 172,840 ICS interactions: §§2–3/Table I.
- Operating since 2018 at publication; no 2026 continuation or operating budget verified.

## Methods and limits

Changing deployment and availability confound trend comparisons. No public packet traces or actor ground truth are supplied. The paper's separate unnamed financial-manipulation incident is **not evidence of first detection by these honeypots**.

## Full-text availability

No library reproduction: the opening notice states "Any other reproduction or transmission requires prior written permission by NATO CCDCOE." The notice permits specified NATO/personal/educational uses; library redistribution was not established.
