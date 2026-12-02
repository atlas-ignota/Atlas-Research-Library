---
type: "source"
kind: "report"
title: "EcoStruxure Geo SCADA Expert"
author: ["Schneider Electric Product Security Office"]
issued: "2023-01-10"
publisher: "Schneider Electric"
link: "https://www.se.com/us/en/download/document/SEVD-2023-010-02/"
report-number: "SEVD-2023-010-02; CVE-2023-22610; CVE-2023-22611"
tier: 2
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["ICS vulnerability disclosure to deployed fix"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# EcoStruxure Geo SCADA Expert server vulnerabilities

**Provenance.** Read original five-page security notification V1.1. Published January 10, 2023; document history dates revision March 14, although digital signature/landing-page metadata use March 13. [Original PDF](https://download.se.com/files?p_Doc_Ref=SEVD-2023-010-02&p_enDocType=Security+and+Safety+Notice&p_File_Name=SEVD-2023-010-02_Geo_SCADA_Security_Notification.pdf).

**Who is behind it.** Product vendor, crediting UK's NCSC for both findings; primary versions/remediation authority, not independent measurement of deployment or attack incidence.

## Facts

- Geo SCADA Expert 2019, 2020 and 2021 releases are affected in "All Versions prior to October 2022" (p.1, affected table). Original vendor disclosure, January 2023. ^f1
- CVE-2023-22610 "could cause Denial of Service against the Geo SCADA server"; CVE-2023-22611 concerns information disclosure (p.1). Network messages to the server database interface are the stated mechanism; both vectors require no prior privileges. Original technical assessment, not observed outages. ^f2
- October 2022 updates "include fixes for these vulnerabilities" (p.2, remediation table). Installation requires restart or redundant-server changeover. October 2022 availability precedes January 2023 public notice; the two dates are not interchangeable. ^f3

## Views

Schneider recommends updating, network restrictions and predeployment testing (pp.2–3). No field-effectiveness measurement supplied.

## Summary

This is a central-server SCADA issue with remote denial-of-service and information-disclosure impacts. Geo SCADA is a general telemetry/remote-SCADA product, so this bulletin cannot establish exposure of U.S. reliability coordinators, balancing authorities or transmission operators.

## Key numbers

Three named annual product releases; October 2022 fix boundary: f1/f3.

## Methods and limits

Affected/remediation rows checked from original extracted table; no numerical result relies on a flattened table. No installed-centre count or product-specific exploitation account.
