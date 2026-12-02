---
type: source
kind: webpage
title: "SW Watchdog"
author: ["ROS Safety Working Group"]
publisher: "GitHub (ros-safety/software_watchdogs)"
link: "https://github.com/ros-safety/software_watchdogs/blob/main/README.md"
accessed: 2026-10-12
license: "Apache 2.0 (README badge)"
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

# SW Watchdog (ROS 2 software watchdogs)

**Provenance.** The README of the `ros-safety/software_watchdogs` repository, a ROS 2 library. It is undated, so `issued` is left out. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the full README via raw.githubusercontent.com (the github.com page returned HTTP 503) and checked all three quotes; all held. The code and tests were not run. Lowered from tier 2 to 3: a small open-source library's documentation.

**Who is behind it.** The ROS 2 Safety Working Group's GitHub organization; the README asks users to tag questions `safety_wg`. Open-source documentation of design intent. It is not a certified safety component, and it reports no field data.

## Facts

- Mechanism: a watchdog that misses heartbeats "declares the *writer* to have failed. A failure results in the watchdog's life cycle state machine to transition to the `Inactive` state along with emitting the corresponding state transition event" (Overview). Detection only; nothing stops by itself. ^f1
- Response is left to the integrator: "A system-level response can be implemented in the event handler to realize patterns such as cold standby, process restarts, *etc.*" (Overview). ^f2
- Configuration pitfall: "DDS does not establish a connection when incompatible QoS times are chosen", and the watchdog's lease must be `>=` the heartbeat's (Usage). ^f3
- Scope: "built and tested under" ROS 2 Rolling with Ubuntu 20.04 (Compatibility). Control-flow monitoring with checkpoints is listed under TODO as something "Future watchdog versions could add". ^f4

## Views

- **ROS Safety Working Group: watchdogs are building blocks.** The README presents heartbeat watchdogs as "a library of (software) watchdogs" that an integrator wires to a "system-level response"; it makes no claim that detection brings a robot to a safe state. ^v1
