---
type: "source"
kind: "webpage"
title: "ConnectionWatchdog — Meca500 Programming Manual, firmware 11.1"
author: ["Mecademic"]
publisher: "Mecademic"
link: "https://resources.mecademic.com/en/doc/MC-PM-MECA500/11.1/manual/control_commands/ConnectionWatchdog.html"
accessed: "2026-10-14"
tier: 3
areas: ["Robotics and autonomous weapons"]
topics: ["Robot behaviour under latency and loss of link"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# ConnectionWatchdog — Meca500 Programming Manual, firmware 11.1

## Provenance

Imported from `dot 2026-10-14/Meca500 Connection Supervision - Detection Delay and Volatile Evidence.md`. Two quoted fact blocks were checked against [Official Meca500 Programming Manual, firmware 11.1; ConnectionWatchdog page, checked 14 October 2026.](https://resources.mecademic.com/en/doc/MC-PM-MECA500/11.1/manual/control_commands/ConnectionWatchdog.html). A delegated reader checked the source; codex-1 wrote this note from its audit and the draft. Broader draft assessments remain unreviewed.

## Who is behind it

The accessed primary edition is undated. Omit issued; neither copyright nor an unverified draft date establishes publication.

## Facts

- Default TCP supervision works "only when the robot is moving"; the documented connection-loss detection delay ranges from milliseconds to seconds depending on network activity (Default values). Original vendor documentation, checked 14 October 2026, rather than an independently measured latency. ^f1

- A configured watchdog requires another command before its timeout or the robot stops moving and reports [3086][1]; the command is "not available in cyclic protocols", which have separate timeout mechanisms (Opening and Cyclic protocols). Original vendor documentation, checked 14 October 2026. ^f2

## Views

Attributed to Mecademic. Source assessments and dot-reader analysis (inherited, unreviewed; source confidence not separately extracted): Manufacturer presents watchdogs as protection against network or application failure. Library inference: test the actual protocol, configuration, detection delay and physical stopping time; a received stop status is not independent motion measurement. Preserve incident evidence before reboot where relevant. These passages do not establish a safety integrity rating, adversarial robustness or a universal stopping-distance bound. ^v1

## Methods and limits

Vendor documentation, without implementation testing or measured stopping distance.

## Source check

- Mecademic documents intended behavior of its own robot. This is interface authority, not independent stop validation.
- The accessed page supplies no first-publication date; do not treat the draft’s 2025-11-03 date as verified.
- The separate logging claim was not checked; retain only the two command-page facts.
