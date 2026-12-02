---
type: source
kind: report
title: "Critical Over-the-Air Vulnerabilities of Hoymiles Microinverters"
author: ["Heinz, Benedikt"]
issued: 2026-07-06
publisher: "Chaos Computer Club (host)"
link: "https://www.ccc.de/system/uploads/383/original/hm_grid_firmware.pdf"
report-number: "Document version 0.1"
accessed: 2026-10-13
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Distributed energy resource compromise and grid stability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Critical Over-the-Air Vulnerabilities of Hoymiles Microinverters

**Provenance.** Read the original 11-page technical report, especially applicability and §§5–8, by following NTC's Hoymiles citation. Cover date is July 6; the revision table records an initial March 22 version and March test milestones. Companion [wireless-interface report](https://www.ccc.de/system/uploads/382/original/hoymiles_dtu_vuln.pdf) and [CCC announcement](https://www.ccc.de/updates/2026/blinkenlights-hoymiles) are related works, not alternate editions of this report.

**Who is behind it.** Independent researcher Heinz, with reverse-engineering-community and CCC contributions. Firsthand equipment testing; CCC advocates stronger IoT regulation. Distinguish the technical test from the announcement's more sweeping physical-destruction language.

## Facts

- Experiments used one HM-400 running firmware 1.0.14, never updated through the vendor cloud (§3, p.4). The author cannot establish protection in "other devices and/or newer firmware versions" (same section). Original test, March 2026, published July 2026. ^f1
- The author installs modified firmware that toggles status lights and the grid relay (§6, pp.6–7). "grid protection relais can be heard clicking" (p.6). Original demonstrated radio-mediated firmware execution, March 2026; no fleet test. ^f2
- Erasing the test device's bootloader leaves it inoperable; repair requires opening the housing and rewriting it via JTAG (§6, p.7). "can only be repaired by opening the housing" (p.7). Original demonstrated recovery barrier, March 2026, not measured semiconductor destruction. ^f3

## Views

- Heinz recommends authenticated firmware/profile updates and owner-authorized changes (§10, p.8). He assesses broader property/safety hazards as possible consequences, beyond the reported relay/firmware experiment. ^v1

## Summary

This is stronger than a simulation for one specific failure mode: the researcher achieves untrusted firmware execution on a real inverter and then makes the test unit unbootable. Normal remote management cannot repair the missing bootloader; physical access and reprogramming are required.

That recovery dependency deserves attention even without blown power electronics. Restoring a large installed fleet might require many visits, access to suitable firmware and an authorized repair process. Those labor and duration consequences are plausible inferences; the source did not test them at scale.

The study also establishes modification of protection-profile data. It does not establish how every commercial hardware protection responds to arbitrary new firmware, or that a power-stage destruction command succeeds. The familiar distinction between software authority and ultimate electrical authority still applies.

The technical report's sample is one older-firmware model, whereas the CCC announcement speaks about broader neighborhood exposure and physical destruction. Keep the narrow demonstrated result when comparing this source with [[Summary Report on Photovoltaics - NTC 2026]] and the existing [[Physical Impact Analysis of Cyberattacks on Inverter-based Consumer Energy Resources]]. None establishes a quantified months-long grid outage.

## Key numbers

- One HM-400; firmware 1.0.14; device produced in week 50 of 2022: §3, p.4.
- Profile test 2026-03-13 and firmware test 2026-03-15: timeline, p.2.
- No counted fleet or measured repair time.

## Methods and limits

Firsthand radio-interface and firmware testing with one owned device; generalization to newer products explicitly uncertain. Physical repair needed after bootloader erasure; damage to power electronics and coordinated bulk-grid consequences remain untested.
