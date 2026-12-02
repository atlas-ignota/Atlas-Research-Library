---
type: source
kind: webpage
title: "Discovered security vulnerabilities within the Digi TransPort WR Series of cellular routers. (Current CVE #’s are undefined)"
author: ["Digi International"]
publisher: "Digi International"
link: "https://www.digi.com/support/knowledge-base/discovered-security-vulnerabilities-within-the-dig"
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

# Discovered security vulnerabilities within the Digi TransPort WR Series of cellular routers. (Current CVE #’s are undefined)

**Provenance.** Vendor knowledge-base advisory found through Digi router searches; read advisory, risk discussion and mitigations. Page last updated September 4, 2025; original issue date is not stated, so issued is omitted. Placeholder CVE strings are not valid identifiers.

**Who is behind it.** Router maker confirms Danila Parnishchev/Kaspersky findings and supplies fixes. It has incentives to emphasize limited exploitability.

## Facts

- Affected models are "WR11, WR21, WR31, WR41, WR44"; recommended firmware is "5.2.19.11 or higher" (Affected Products; opening). As of last-updated September 4, 2025; original vendor confirmation of SNMP, FTP and command-line flaws. ^f1
- Vendor testing reports the "device appropriately rebooted"; remote code execution is discussed as potential, not demonstrated public exploitation (History; SNMP). Same edition, original vendor tests. No exposed-device or installed-fix count. ^f2

## Views

- Digi warns public-APN use can expose services to the internet and advises disabling or restricting FTP/SNMP if immediate patching is impractical (Evaluation of Risk; Mitigation). No quantified effectiveness. ^v1
