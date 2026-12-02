---
type: source
kind: webpage
title: "rtde_set_watchdog(variable_name, min_frequency, action='pause')"
author: ["Universal Robots"]
publisher: "Universal Robots (Script manual, software 5.19)"
link: "https://www.universal-robots.com/manuals/EN/HTML/SW5_19/Content/prod-scriptmanual/G5/rtde_set_watchdog_variable_name.htm"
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

# rtde_set_watchdog (Universal Robots script manual, SW 5.19)

**Provenance.** The URScript manual entry for `rtde_set_watchdog`, software version 5.19; undated. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole entry with `fetch-source` and checked all three quotes; all held. Lowered from tier 2 to 3.

**Who is behind it.** Universal Robots documenting its own scripting API. Reliable for API behaviour; not a safety rating.

## Facts

- Function: "This function will activate a watchdog for a particular input variable to the RTDE. When the watchdog did not receive an input update for the specified variable in the time period specified by min_frequency (Hz), the corresponding action will be taken" (description). ^f1
- Actions and default: "Either "ignore", "pause" or "stop" the program on a violation of the minimum frequency. The default action is "pause"" (Parameters, action). The watchdog exists only if a program calls the function. ^f2
- Lifecycle: "All watchdogs are removed on program stop" (description). "Only one watchdog is necessary per RTDE input package to guarantee the specified action on missing updates" (note). ^f3

## Views

None: the entry is descriptive.
