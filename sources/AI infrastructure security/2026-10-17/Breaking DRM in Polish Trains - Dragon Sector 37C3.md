---
type: source
kind: report
title: "Breaking “DRM” in Polish Trains"
author: ["Redford","q3k","MrTick"]
issued: 2023-12-27
publisher: "37th Chaos Communication Congress / Chaos Computer Club"
link: "https://media.ccc.de/v/37c3-12142-breaking_drm_in_polish_trains"
accessed: 2026-10-17
tier: 1
areas: ["AI infrastructure security"]
topics: ["Product recalls and safety-stop implementation"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Breaking “DRM” in Polish Trains

**Provenance.** Original reverse-engineers' 37C3 slide deck, read in its PDF text with page boundaries; talk date/attribution checked by the reading sub-agent on the conference page. Found through the Newag case. Full text: Breaking DRM in Polish Trains - Dragon Sector 37C3 - Full text; controller-credential slide omitted. The recording was not watched in full.

**Who is behind it.** Three cybersecurity/reverse-engineering researchers loosely affiliated with Dragon Sector. SPS commissioned the initial investigation in May2022 (p.5); they later served other operators/workshops. Their [11December statement](https://kolejowyportal.pl/czlonkowie-dragon-sector-odpowiadaja-na-zarzuty-newagu/) claims preservation of firmware copies with some unnamed independent auditors and says they altered controller state rather than controller code. This is interested-party technical evidence, with code excerpts and firmware hashes, not an independent regulator's attribution. Newag denies deliberate-failure code: [[Newag December 2023 denial of deliberate train lockouts]].

## Facts

- The research timeline says "2022/08: We managed to unlock the ﬁrst 45WE" (p.5). As of the 2023-12-27 presentation; original researchers' account of successful restoration, not a comprehensive bypass count. ^f1
- Their examined set was "Analyzed trains: 30 Trains with locks: 24" (p.71). As of presentation; original selected-case firmware analysis. These are implementations examined, not 24 observed disable events or a representative fleet failure rate. ^f2
- Common onboard logic used "10 days without reaching 60km/h for 3 minutes" with additional checks (p.51); later versions changed the interval to 20/21 days and added geofencing (p.52). As of analyzed firmware; original code analysis, not a radio-issued command. ^f3
- Trigger counts in the examined set were long stop23, serial checks20+, geofencing2, and compressor kilometer/date1; the geography category is "Long stop + GPS geofencing (2)" (p.71). As of presentation; original prevalence among sampled implementations, overlapping categories. ^f4
- An undocumented bridge connected to local telematics: "in one case could be locked by it" (p.66, UDP/CAN converter). As of analyzed versions; original code-path finding. No actual over-the-air command, sender or remote invocation ledger is established. ^f5
- A manual unlock interface was removed in later code, but "we can still trigger the logic" (p.65). Four Polregio trains repeatedly relocked after power cycles (p.69: "Locks up again after powercycle"); researchers declined code modification and describe subsequent Newag servicing changing the lock logic. As of presentation; original case account, not a durable bypass of every implementation. ^f6
- The calendar condition produced repeated November/December windows, summarized "Compressor breaks November 21st-30th and December 21st-31st" (p.61). As of analyzed code; original interpretation of a conjunction of day/month/year tests, not a single irreversible expiry date. ^f7

## Views

- Researchers interpret location- and maintenance-related conditions, serial checks, hidden state and later changes as deliberate restrictions on independent maintenance. They are highly confident in that attribution; Newag contests it. Neither the slides nor this note establish a final legal finding about the author's identity or intent. ^v1

## Summary

The presentation reconstructs no-start behavior in Newag Impuls trains after independent maintenance. Researchers examined controller firmware, compared working and immobilized units and located persistent lock state and the code conditions setting it. Their timeline reports the first restored 45WE in August2022. The eventual examined set contained thirty trains, twenty-four with some lock logic. That selected sample arose from commissioned problem cases and does not estimate the proportion of the entire fleet ever disabled.

Most documented triggers ran onboard. The common condition was a long period without sufficient movement, later extended and combined with geofencing; other variants checked component identities, inverter firmware, odometers or calendar conditions. Two analyzed trains had a combined stop/geofence mechanism. One compressor-lock variant used kilometer/date logic, and its date test created recurring late-November/late-December windows. These are fielded examples of condition-based inhibition, not evidence of a universal live remote shutdown service.

There was also a narrower network path: an undocumented UDP/CAN bridge on some trains, with at least one controller capable of taking a lock input from it. The slides do not establish that an outside actor transmitted a radio command. The researchers separately deny GSM/Internet firmware-update capability in their December statement, which should not be confused with the bridge's lock function.

Circumvention was possible in some cases by state manipulation or invoking unlock logic, but four Polregio units relocked after power cycles and later software removed a button interface. This is concrete bypass and adaptation evidence, with no full success denominator or durable fleet-wide bypass rate. Attribution remains disputed and must be read alongside the manufacturer's denial and later legal records.

## Key numbers

- 30 examined/24 containing locks; overlapping trigger categories23,20+,2,1 and1+ (p.71; f2–f5).
- Four repeatedly relocking Polregio units (p.69; f6), not four permanently defeated locks.

## Methods and limits

- Decompiled controller code, persistent-state comparison, firmware hashes and selected operator incidents. Image-only pages were not used for numerical claims. No whole-fleet event ledger, actual remote-command record, independent signed code-author attribution or general circumvention rate.
