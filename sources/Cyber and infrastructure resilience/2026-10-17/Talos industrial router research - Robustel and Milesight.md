---
type: source
kind: post
title: "The many vulnerabilities Talos discovered in SOHO and industrial wireless routers post-VPNFilter"
author: ["Cisco Talos"]
issued: 2023-08-02
publisher: "Cisco Talos"
link: "https://blog.talosintelligence.com/router-researcher-vulnerability-spotlight-23/"
accessed: 2026-10-17
tier: 3
areas: ["Cyber and infrastructure resilience"]
topics: ["ICS vulnerability disclosure to deployed fix"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The many vulnerabilities Talos discovered in SOHO and industrial wireless routers post-VPNFilter

**Provenance.** Original research retrospective found through Robustel searches. Read opening, Robustel and Milesight sections and their linked-report index; individual exploit advisories were not all read.

**Who is behind it.** Cisco's vulnerability researchers; Francesco Benvenuto conducted Robustel research. Cisco sells competing networking/security products.

## Facts

- Robustel work produced "10 unique reports" and "26 CVEs" (Robustel R1510 → Background). As of August 2, 2023; original research accounting, not 26 victims. Most testing targeted the web server. ^f1
- Milesight testing could "attack the remote access solution software" and chain management-VPN bypass to router code execution (Milesight UR32L → Notable Vulnerabilities; TALOS-2023-1701 and TALOS-2023-1697). Original laboratory result; same date. A remote-access gateway can therefore remain a dependency after hiding direct management. ^f2

## Views

- Talos recommends common input-validation routines to prevent inconsistent checks in Robustel firmware (Research Recommendations); no fleet-effect estimate. ^v1
