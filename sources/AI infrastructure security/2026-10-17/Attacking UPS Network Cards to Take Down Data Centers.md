---
type: "source"
kind: "post"
title: "Attacking UPS Network Cards to Take Down Data Centers"
author: ["Mens, Vera"]
issued: "2026-06-09"
publisher: "Claroty Team82"
link: "https://www.claroty.com/team82/research/attacking-ups-network-cards-to-take-down-data-centers"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Datacentre power and cooling management vulnerabilities"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Attacking UPS Network Cards to Take Down Data Centers

**Provenance.** Original June 9, 2026 Team82 write-up, read from the helper’s article text after following the Vertiv/CISA lead. It discusses CVEs and a CISA advisory issued in 2025; disclosure identifiers and write-up date are distinct.

**Who is behind it.** Vera Mens of Claroty Team82, which sells CPS/OT protection. First-hand reverse engineering and laboratory testing; the title’s whole-data-centre impact is a projected consequence, not a documented facility takedown.

## Facts

- The target cards provide UPS network access: “the most popular is Liebert IS-UNITY-DP and Liebert RDU101, which we researched” (Choosing a Research Target). As of June 2026; original test description. ^f1
- The lab changed the device password without its original password and logged in: “We have successfully changed the password and logged in to the Web UI” (CVE-2025-46412, figure caption). As of June 2026; original lab outcome. ^f2
- The article says “we were able to shut off connected devices and change configurations” (CVE-2025-46412). As of June 2026; researcher’s lab report. The published setup powers a standalone card, and does not specify the connected load for that shutdown claim; it does not document an entire facility outage or equipment destruction. ^f3
- The second issue “requires authentication (which can be bypassed with the first issue)” (CVE-2025-41426). As of June 2026; original research, an important prerequisite beyond the headline RCE claim. The shown debugger result overwrites a return pointer; no operational datacentre compromise is presented. ^f4
- Recommended fixes are “Update Liebert RDU101 to v1.9.1.2_0000001” and “update IS-UNITY to v8.4.3.1_00160” (Summary). As of June 2026; vendor remediation relayed by researcher. ^f5

## Views

- Mens argues the UPS management card is a high-impact boundary because requesting output-off can stop its loads and because cards integrate with protocols and other management platforms. A whole-facility effect is conditional on deployment topology and is not measured in the study. ^v1

## Summary

Team82 investigated network cards that give UPSs web management and integration through protocols such as SNMP, Modbus and BACnet. The researchers analyzed RDU101 firmware in a constrained Raspberry Pi environment and obtained a physical UNITY-DP card to validate findings. They explain that full application emulation was incomplete: the proprietary PLDServer was not running, but authentication logic could be examined. They subsequently powered the physical card separately and confirmed that an authentication-bypass route allowed uploading a configuration that changed a password, followed by successful login.

The report also identifies a stack overflow in the web layer and shows return-pointer control. It explicitly says that this second flaw requires authentication and can be chained with the first. It claims connected-device shutdown and configuration changes, while the equipment described in detail is a standalone card. This supports a laboratory management-compromise finding, with reported power-control consequences, rather than a measured data-centre-wide shutdown or hardware damage. CISA’s 2025 advisory supplies the official affected and fixed versions and the contemporaneous no-known-public-exploitation qualification.

## Key numbers

- Two CVEs: CVE-2025-46412 and CVE-2025-41426; each CVSS v3.1 9.8 (Executive Summary).
- Fix versions in Facts f5; no count of compromised customers or disabled servers.

## Methods and limits

- Firmware static/dynamic analysis, incomplete emulation, and a physical second-hand network card.
- The article withholds sensitive actual routes; do not infer them from illustrative pseudo-code.
- No production attack, independently validated full-facility effect or equipment-destruction test.
