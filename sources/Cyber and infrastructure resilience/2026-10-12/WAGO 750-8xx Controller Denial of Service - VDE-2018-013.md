---
type: source
kind: webpage
title: "WAGO: 750-8xx Controller Denial of Service"
author: ["WAGO", "CERT@VDE"]
issued: 2018-08-17
publisher: "CERT@VDE"
link: "https://certvde.com/en/advisories/VDE-2018-013/"
report-number: "VDE-2018-013"
accessed: 2026-10-12
tier: 3
areas: ["Cyber and infrastructure resilience"]
topics: ["OT asset discovery and active scanning risk"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# WAGO: 750-8xx Controller Denial of Service

**Provenance.** Read complete manufacturer-coordinated advisory, found through WOOT18. Page lists last update 2025-09-22; accessed current text. Corroborates [[You Snooze You Lose - Measuring PLC Cycle Times under Attacks]], not another independent experiment.

**Who is behind it.** WAGO product vendor and CERT@VDE coordinator; credits Augsburg/Berlin discoverers. Vendor defines affected releases and mitigation; no independent production-incident sample.

## Facts
- High network load affects CPU and cycle timing: "the configured cycle time can be influenced" (Impact). As of access; original vendor acknowledgement of cited research. ^f1
- Recovery is transient: "After high network load is removed, the device continues to operate in normal mode" (Impact). Same date; original vendor description, not permanent hardware damage. ^f2
- Affected products table: 750-831 firmware ≤01.02.29(09), 750-880 ≤01.07.03(10), 750-889 ≤01.07.13(10), 750-8100 ≤02.05.23(08). Evidence quote: "Affected versions" (table heading). Same date; vendor applicability. ^f3

## Views
- WAGO recommends isolation/firewall protection and switch rate limiting matched to application needs (Remediation). No universally safe rate or scan profile supplied. ^v1
