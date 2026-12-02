---
type: source
kind: article
title: "JungleSec Ransomware Infects Victims Through IPMI Remote Consoles"
author: ["Abrams, Lawrence"]
issued: 2018-12-26
publisher: "BleepingComputer"
link: "https://www.bleepingcomputer.com/news/security/junglesec-ransomware-infects-victims-through-ipmi-remote-consoles/"
accessed: 2026-10-19
tier: 3
areas: ["AI infrastructure security"]
topics: ["Hardware control authority and firmware recovery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# JungleSec Ransomware Infects Victims Through IPMI Remote Consoles

**Provenance.** Original reporting based on interviews with affected Linux-server users, found through the incident-history search. Read infection account and mitigation sections. This is primary interview reporting, not a vendor forensic report.

**Who is behind it.** Lawrence Abrams is BleepingComputer's owner and editor, with malware-removal and computer-forensics expertise. One victim is named and another uses a pseudonym; the accounts are not independently validated with forensic evidence in the article.

## Facts

- The account relies on "two victims" and says one interface used "default manufacturer passwords" (Installing JungleSec through IPMI). As of December 26, 2018; original interviews. The other victim's vulnerability explanation is speculation, with no identified CVE. ^f1

- Attackers rebooted Linux hosts into "single user mode" and used ccrypt (same section). As of December 26, 2018; repeats victim accounts of host-level ransomware installed through management access, not a demonstrated BMC firmware implant. ^f2

## Views

- Abrams recommends replacing default credentials, access controls, private/VPN management paths and protecting bootloader access. No vendor patch or measured mitigation outcome is supplied. ^v1
