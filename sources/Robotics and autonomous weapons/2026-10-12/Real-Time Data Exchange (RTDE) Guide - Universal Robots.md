---
type: source
kind: webpage
title: "Real-Time Data Exchange (RTDE) Guide"
author: ["Universal Robots"]
publisher: "Universal Robots"
link: "https://docs.universal-robots.com/tutorials/communication-protocol-tutorials/rtde-guide.html"
accessed: 2026-10-12
tier: 3
areas: ["Robotics and autonomous weapons"]
topics: ["Robot behaviour under latency and loss of link"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Real-Time Data Exchange (RTDE) Guide (Universal Robots)

**Provenance.** Universal Robots' developer guide to RTDE, the interface external programs use to exchange data with a UR robot controller. It is undated and maintained online, so `issued` is left out. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the page with `fetch-source` and checked the quote; it held. The guide's full field tables were not reviewed. Lowered from tier 2 to 3.

**Who is behind it.** Universal Robots, a major maker of collaborative robot arms, documenting its own interface. Reliable for interface semantics. It says nothing about how deployed systems are programmed.

## Facts

- Input semantics: "Inputs retain their last received value, and only one RTDE client can control a specific variable at any time" (Key features, Input messages). So if an external client stops sending, the controller keeps the last value it received; it does not clear it. ^f1

## Views

None: the guide is descriptive. The paired watchdog function, [[rtde_set_watchdog - Universal Robots script manual]], is how a program is told to react when updates stop.
