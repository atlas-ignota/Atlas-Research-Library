---
type: source
kind: report
title: "Privilege Escalation and OS Command Injection Vulnerabilities in Cellular Routers, Secure Routers, and Network Security Appliances"
author: ["Moxa"]
issued: 2025-01-03
publisher: "Moxa"
link: "https://www.moxa.com/en/support/product-support/security-advisory/mpsa-241155-privilege-escalation-and-os-command-injection-vulnerabilities-in-cellular-routers%2C-secure-routers%2C-and-netwo"
accessed: 2026-10-17
tier: 3
areas: ["Cyber and infrastructure resilience"]
topics: ["ICS vulnerability disclosure to deployed fix"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
report-number: "MPSA-241155 V1.4"
status: unreviewed
standing: noncanonical
---

# Privilege Escalation and OS Command Injection Vulnerabilities in Cellular Routers, Secure Routers, and Network Security Appliances

**Provenance.** Original vendor advisory MPSA-241155 V1.4, found through OnCell searches. Read descriptions, product/solution tables and revision history; inspected HTML row structure for model/version pairing.

**Who is behind it.** Manufacturer disclosing issues reported by Lars Haulin; commercial incentive to show remediation.

## Facts

- CVE-2024-9138 involves "hard-coded credentials" and authenticated privilege escalation; CVE-2024-9140 command injection is classified remotely exploitable without authentication (Summary; scoring table). Original vendor assessment as of V1.4, April 27, 2026. ^f1
- OnCell G4302-LTE4 is listed with "Firmware version 3.13 and earlier" affected and fix "firmware version 3.18 or later" (Affected Products; Solutions). Same edition; model/version rows verified in HTML. No installed-fix census. ^f2
- Revision history distinguishes first release "January 3, 2025" from OnCell solution update "April 27, 2026". Original publication/change milestones, not disclosure-to-installation times. ^f3

## Views

- Moxa recommends minimizing internet exposure and restricting SSH to trusted networks (Mitigations); no measured intervention effect. ^v1
