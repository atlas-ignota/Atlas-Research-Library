---
type: source
kind: report
title: "CosmicStrand: the discovery of a sophisticated UEFI firmware rootkit"
author: ["Kaspersky GReAT"]
issued: 2022-07-25
publisher: "Kaspersky Securelist"
link: "https://securelist.com/cosmicstrand-uefi-firmware-rootkit/106973/"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Hardware control authority and firmware recovery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# CosmicStrand: the discovery of a sophisticated UEFI firmware rootkit

**Provenance.** Original Kaspersky report and official Securelist replies dated July 27 and November 14, 2022; found through the named case. Earlier 360 research is a separate work, linked below.

**Who is behind it.** Kaspersky's Global Research and Analysis Team investigates its own product telemetry. Its recovery replies are vendor advice.

## Facts
- Visible victims were private individuals "using the free version of our product" ("Victims"), in China, Vietnam, Iran and Russia. As of July 2022; original Kaspersky observations. ^f1
- The supposed secondhand-board infection route remained unverified: "We were unable to confirm this information." ("Affected devices"). As of July 2022; repeats and qualifies [360's earlier investigation](https://bbs.360.cn/thread-14959110-1-1.html). ^f2

## Views
- Securelist advises to "re-flash the firmware of the motherboard", or replace it and reinstall Windows (July 27 official reply). A later reply cautions there are "no 100% safe methods" (November 14). No actual customer recovery or numerical confidence is supplied. ^v1

## Summary
Analyzed ASUS/Gigabyte firmware images implicated motherboard-level persistence, while the initial infection mechanism stayed uncertain.

## Key numbers
- Four countries (f1); no published repair duration, labor or cost.

## Methods and limits
Firmware analysis and limited victim telemetry. An in-memory payload observation does not establish a restoration outcome. Advice in comments is prescriptive; the article does not report completed reflashing or board replacement.
