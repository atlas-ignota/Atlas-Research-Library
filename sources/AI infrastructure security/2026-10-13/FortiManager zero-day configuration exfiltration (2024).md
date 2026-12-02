---
type: source
kind: post
title: "Investigating FortiManager Zero-Day Exploitation (CVE-2024-47575)"
author: ["Castelan, Foti","Thauer, Max","Glab, JP","Roncone, Gabby","Ahmed, Tufail","Wilson, Jared"]
issued: 2024-10-23
publisher: "Google Cloud"
link: "https://cloud.google.com/blog/topics/threat-intelligence/fortimanager-zero-day-exploitation-cve-2024-47575"
accessed: 2026-10-13
tier: 3
areas: ["AI infrastructure security"]
topics: ["Attacks on AI infrastructure and model weights"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Investigating FortiManager Zero-Day Exploitation (CVE-2024-47575)

**Provenance.** Original Mandiant/Fortinet investigation; summary, artifact tables and follow-on limits read.

**Who is behind it.** Commercial incident-response collaboration with affected vendor; precise artifacts but incomplete request capture.

## Facts

- Scope was "50+ potentially compromised FortiManager devices" (Summary). As of October 2024; original investigation, not a confirmed-victim census. ^f1
- Attackers "staged and exfiltrated the configuration data" (Summary), including password hashes; earliest observed exploitation June 27, 2024. Original forensic conclusion, with archive/traffic correlation in Table 2. ^f2

## Views

- Mandiant recommends forensic investigation and restrictions on management access; attribution and motivation remained unresolved. ^v1
