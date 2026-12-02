---
type: source
kind: report
title: "Modicon M580 Controller: Firmware History Release Notes"
author: ["Schneider Electric"]
issued: 2024-07
publisher: "Schneider Electric"
link: "https://www.se.com/it/it/download/document/BMEx58x0x0S_SV03.99.09/"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Software supplier security duties and adoption incentives"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
report-number: "RN0000000110.03"
status: unreviewed
standing: noncanonical
---

# Modicon M580 firmware security history

## Provenance
July 2024 firmware-history edition, read legal notice and v4.01/v4.20 sections. [Official PDF](https://download.schneider-electric.com/files?p_Doc_Ref=BMEx58x0x0S_SV03.99.09&p_File_Name=RN0000000110-03_M580_FW_History_Release_Notes_FINAL_20240701.pdf).

## Who is behind it
Manufacturer release documentation, not independent validation. The notice bars reproduction/transmission without permission: "without the prior written permission of Schneider Electric" (legal page, p. 2). No library full text made.

## Facts
- July 2022 v4.01 removes HTTP and FTP data-storage/firmware upload and adds secure firmware updating through EADM/HTTPS (p. 15: "Removed HTTP protocol"). As of July 2022; original release history. ^f1
- November 2023 v4.20 introduces "Filtered (default)" engineering-link mode: secure engineering drivers while keeping ordinary SCADA/controller connectivity; insecure engineering monitoring remains read-only (pp. 11–12). Optional Enforced mode restricts protocols further (p. 13). As of November 2023; original. ^f2
- Older hardware compatibility and prerequisite upgrades constrain migration (pp. 10–12: "Inoperable Equipment"). As of July 2024 edition; original warnings. ^f3

## Views
- Library reading: secure engineering defaults can coexist with nonsecure operational protocols because deployment compatibility matters. These changes predate CISA's pledge and CRA adoption; no causal regulatory attribution is given. ^v1

## Summary
The release history documents safer update transport and engineering links in successive controller versions. Default filtering retains legacy SCADA/controller access, while an optional stricter mode can remove it. It therefore supports a narrower claim than universal encrypted communications or complete protection across all deployed M580 systems.

## Key numbers
v4.01: July 2022; v4.20: November 2023; reviewed edition July 2024.

## Methods and limits
Version documentation, no installed-base uptake or compromise measurement. Availability, default and deployment are separate. Secure update transport alone does not prove cryptographic firmware-signature enforcement.
