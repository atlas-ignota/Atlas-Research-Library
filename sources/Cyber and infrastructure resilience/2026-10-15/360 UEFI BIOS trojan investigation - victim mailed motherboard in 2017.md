---
type: source
kind: post
title: "谍影追踪：全球首例UEFI主板BIOS木马分析"
author: ["360 Security Center"]
issued: 2017-05-03
publisher: "360 Community"
link: "https://bbs.360.cn/thread-14959110-1-1.html"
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

# 谍影追踪：全球首例UEFI主板BIOS木马分析

**Provenance.** Chinese-language original investigation on 360's community site, posted by the account 飞机飞行; read introduction and analysis opening. Found through Kaspersky's CosmicStrand citation. English descriptions here are paraphrases.

**Who is behind it.** 360's security engineers describe their assistance to an unnamed user. Public forum account is the poster, not a verified individual author list. Claims of being first are the source's own.

## Facts
- An unfamiliar account and repeated antivirus alerts persisted after OS rebuilding: "即使重装系统仍然无法清除病毒" (§0x00). As of May 2017; original victim report as recounted by investigators. ^f1
- After remote triage, investigators requested motherboard shipment to "360公司北京总部" (§0x00). As of May 2017; original description of physical acquisition for analysis, not a completed repair. ^f2

## Views
- 360 recommends BIOS reflashing to eliminate this implant (§0x00). It does not say that investigators performed the reflash or returned a verified-clean board. No numerical confidence stated. ^v1

## Summary
This earlier CosmicStrand-related work supplies a concrete symptom-to-investigation chain absent from later anonymous telemetry reports: repeated OS-level failure led to remote assistance and physical motherboard analysis.

## Key numbers
- One user case; ASUS B85M-G-ASUS-0904 image (§2.1). No shipping/analysis/recovery duration or cost.

## Methods and limits
Original hardware/firmware investigation, read selectively. Proposed reseller/programmer entry is inference. Physical shipment establishes an investigative requirement in this case; it is not evidence that all firmware incidents require shipment.
