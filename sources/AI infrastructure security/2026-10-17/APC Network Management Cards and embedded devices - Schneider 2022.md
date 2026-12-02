---
type: "source"
kind: "report"
title: "APC by Schneider Electric Network Management Cards (NMC) and NMC Embedded Devices"
author: ["Schneider Electric"]
issued: "2021-11-09"
publisher: "Schneider Electric"
link: "https://www.se.com/us/en/download/document/SEVD-2021-313-03/"
report-number: "SEVD-2021-313-03, Version 2.0"
accessed: "2026-10-17"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Datacentre power and cooling management vulnerabilities"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# APC by Schneider Electric Network Management Cards (NMC) and NMC Embedded Devices

**Provenance.** Vendor security notification, original November 9, 2021; read Version 2.0, May 10, 2022, PDF pp.1–2,6–9. Found while searching cooling-specific advisories. [Direct PDF](https://download.schneider-electric.com/files?p_Doc_Ref=SEVD-2021-313-03&p_enDocType=Security+and+Safety+Notice&p_File_Name=SEVD-2021-313-03_APC_NMC_Security_Notification_V2.0.pdf). The download page/digital signature show May 6, but document headers and revision control explicitly date V2.0 May 10; these are not treated as the same event date.

**Who is behind it.** Affected equipment vendor, crediting FortiGuard researchers Chua Wei Kiat and Thanh Nguyen and Nozomi’s Andrea Palanca. Vendor acknowledgment/remediation record, with incentives to contain impact claims; no field-attack investigation.

## Facts

- The same notification spans UPS, power distribution, cooling, environmental and battery-management products; potential effects include “loss of device functionality” (p.1, Overview). As of May 10, 2022; original vendor assessment, not an observed outage. ^f1
- Cooling scope explicitly includes InRow, Uniflair perimeter products, Aquaflair and Trim chiller displays, BCWC chillers and refrigerant distribution units (p.6). The affected row says “NMC2 AOS V6.9.6 and prior”; fixes are “V7.0.4 or later” of the listed cooling applications (p.6). As of May 2022; vendor product table, row alignment checked in page-layout extraction. This does not imply the same fix threshold for every UPS/PDU product in the larger notification. ^f2
- Five XSS flaws have user-interaction prerequisites; CVE-2021-22810 says “when a privileged account clicks” a crafted URL (p.1). CVE-2021-22815 separately permits troubleshooting-archive exposure (p.2). As of May 2022; vendor vulnerability taxonomy, not a uniform unauthenticated controller-takeover claim. ^f3

## Views

- Schneider recommends patch testing, secured administrator workstations, network separation and preventing direct internet access (pp.7–8). No measured security efficacy or physical damage is documented. ^v1
