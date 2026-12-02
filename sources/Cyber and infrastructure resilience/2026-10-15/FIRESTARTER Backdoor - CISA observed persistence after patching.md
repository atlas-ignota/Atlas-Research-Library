---
type: source
kind: report
title: "FIRESTARTER Backdoor"
author: ["Cybersecurity and Infrastructure Security Agency","UK National Cyber Security Centre"]
issued: 2026-04-23
publisher: "CISA"
link: "https://www.cisa.gov/news-events/analysis-reports/ar26-113a"
report-number: "AR26-113A"
accessed: 2026-10-15
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Hardware control authority and firmware recovery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# FIRESTARTER Backdoor

**Provenance.** Official malware-analysis report; collection, incident chronology, functionality, detection and response sections read, plus mitigation and appendix material. Found while following ED 25-03 forward. FIRESTARTER Backdoor - CISA observed persistence after patching - Full text.

**Who is behind it.** CISA and NCSC jointly assess one recovered sample; Cisco contributed. The unnamed agency case is direct forensic evidence, not a disclosed fleet survey.

## Facts
- CISA's continuous monitoring found "suspicious connections" on an agency Firepower appliance, validated with staff, then recovered FIRESTARTER in forensics ("FIRESTARTER Collection"). As of April 2026; original incident discovery chain. ^f1
- The implant was deployed before September 25, 2025 and "persisted through remediation"; attackers used it to deploy LINE VIPER in March 2026 ("Threat Actor Activity"). As of April 2026; original investigation, with exact installation/initial-access dates unknown. ^f2
- Primary detection is "memory analysis" ("Detection"). CISA says Sigma rules do not provide effective detection for this malware. As of April 2026; original agency analysis of this sample. ^f3
- The response sequence includes leaving all power disconnected for "one minute" ("Incident Response", Other U.S. Organizations). As of April 2026; prescribed step duration, not measured total recovery time. ^f4

## Views
- CISA/NCSC assess that initial exploitation probably preceded patching; this is explicitly unconfirmed. They require preserving evidence and coordinated response for federal agencies, then physical power removal as directed. Scope of the claim is removing FIRESTARTER persistence, not proving the entire environment clean. ^v1

## Summary
This is the clearest observed failed recovery in the corpus. A previously compromised appliance retained access despite the September fixes and was used again in March. Initial access is assessed early September; the firm public dates are pre-September-25 deployment and March reuse.

FIRESTARTER is an ELF implant in the FXOS software environment. It copies itself into reboot-persistent storage when orderly shutdown signals arrive. It is not evidence that every affected platform had a modified SPI/UEFI image or immutable silicon compromise.

## Key numbers
- One observed successful implant on a Firepower device running ASA (Executive Summary).
- Pre-September 25, 2025 deployment to March 2026 reuse spans roughly six months; this is persistence evidence, not time to recovery.
- One-minute disconnection is a prescribed substep (f4).

## Methods and limits
Monitoring, forensic engagement and reverse engineering. No completed agency reimage, replacement, post-repair independent attestation, downtime, labor or monetary cost is disclosed. Compare [[Cisco FXOS persistence advisory - reimage and regenerate configuration]] for vendor cleanup instructions.
