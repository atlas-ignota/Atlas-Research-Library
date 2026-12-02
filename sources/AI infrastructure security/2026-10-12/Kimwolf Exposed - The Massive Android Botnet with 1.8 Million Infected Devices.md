---
type: source
kind: post
title: "Kimwolf Exposed: The Massive Android Botnet with 1.8 Million Infected Devices"
author: ["Wang, Hao", "Alex.Turing", "rootkiter", "Acey9"]
issued: 2025-12-17
publisher: "QiAnXin XLab"
link: "https://blog.xlab.qianxin.com/kimwolf-botnet-en/"
accessed: 2026-10-12
tier: 3
areas: ["AI infrastructure security"]
topics: ["Durability and rebound after botnet takedowns"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Kimwolf Exposed

**Provenance.** Original reverse engineering and sinkhole observations; parallel reader read the report, and I checked chronology and scale passages.

**Who is behind it.** Security vendor's research laboratory, directly involved in one domain takeover. Other disruptions are attributed to unknown parties. IP counts are not unique devices.

## Facts

- After December 4, 2025 resolution disruption, a December 6 sample "enabled 6 new C2 domains" (Timeline). Original configuration observation, not verified restoration of all bots. ^f1
- Following December 10 disruption, a December 11 sample's "C2 port was not open" (Timeline). Original observation; one-day replacement configuration did not establish availability. ^f2
- On December 12 it added "introducing ENS domains" (Timeline; Technical details): a mutable blockchain text record points to an external command server. Original, 2025. ^f3

## Views

- XLab attributes the change to repeated takedowns. Its declining sinkhole counts followed configuration replacement, so they cannot measure the surviving population. No measured time to comprehensive shutdown. ^v1
