---
type: source
kind: webpage
title: "Detection Guide for Continued Attacks against Cisco Firewalls by the Threat Actor behind ArcaneDoor"
author: ["Cisco"]
issued: 2026-04-24
publisher: "Cisco Security"
link: "https://sec.cloudapps.cisco.com/security/center/resources/detection_guide_for_continued_attacks"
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

# Detection Guide for Continued Attacks against Cisco Firewalls by the Threat Actor behind ArcaneDoor

**Provenance.** Vendor guide version 1.2, April 24, 2026; main text read. Found from official Cisco/CISA references. Related [event response](https://sec.cloudapps.cisco.com/security/center/resources/asa_ftd_continued_attacks) also read for investigation context.

**Who is behind it.** Cisco documents its own products and support-assisted investigation. Instructions describe vendor checks, not independent whole-device assurance.

## Facts
- Modified boot firmware can be flagged by "firmware_update.log" after specified ASA upgrades ("Bootloader and/or ROMMON Verification Failure"). As of April 2026; original vendor behavior description. ^f1
- Failed verification causes the device to reboot "to load a clean system immediately afterward" (same section). As of April 2026; claimed remediation behavior, without a published victim completion record. ^f2
- The diagnostic counter normally runs "once every 60 seconds" ("Checkheaps Manipulation"). As of April 2026; vendor diagnostic baseline, not a cleanup-duration measure. ^f3

## Views
- Cisco recommends full forensic collection after suspicious counter/log behavior and support escalation after verification failure. These indicators warrant investigation rather than conclusive compromise findings ("Detection Guidance"). Confidence unquantified. ^v1

## Summary
The guide supplies a specific update-time bootloader/ROMMON check for older ASA models, alongside network and memory indicators.

## Key numbers
- Check upgrades: ASA 9.12.4.72 or 9.14.4.28 (f1 section). These are version identifiers.

## Methods and limits
Operational guide; no recovered-device denominator, elapsed cleanup time or cost. Its 2026 FXOS warning and older ASA verification section address different persistence locations.
