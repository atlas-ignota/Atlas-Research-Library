---
type: source
kind: "report"
title: "The pumpkin eclipse"
author: ["Black Lotus Labs"]
issued: "2024"
publisher: "Lumen Technologies"
link: "https://www.lumen.com/blog/en-us/pumpkin-eclipse"
tier: 1
accessed: 2026-10-16
areas: ["Cyber and infrastructure resilience"]
topics: ["Recovery of damaged field devices"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The pumpkin eclipse

**Provenance.** Original investigator report, read in the publisher's current HTML and verified helper extraction. Published May 2024; the June 7 correction is essential. The former URL https://blog.lumen.com/the-pumpkin-eclipse/ now redirects to a homepage. Working extraction retained; no publisher-licensed full-text republication established in this pass.

**Who is behind it.** Lumen's network threat researchers combine their telemetry, Censys scans and customer reports. Lumen sells security services; this is an external investigation, without the affected provider's repair ledger.

## Facts

- The reported October 25–27, 2023 destructive event required a “hardware-based replacement” (Executive summary). Original investigation, published 2024; replacement statements partly derive from customer accounts. ^f1
- Scans lost 49% of discoverable modems; investigators observed a “drop of ~179k IP addresses” carrying ActionTec banners (Introduction). As of October 2023; original scan analysis, not a count of repaired devices. ^f2
- The June 7, 2024 correction identifies ActionTec as the “primary devices impacted”; other vendors' disappearing banners may reflect ISP containment (update). Original revised assessment: the familiar 600,000 headline is not a validated bricked-device or replacement count. ^f3
- Researchers had “not yet been able to recover the destructive module” (Lua scripts). As of the retrieved report; Chalubo analysis does not independently establish which firmware regions or bootloaders were erased. ^f4

## Views

- Black Lotus Labs assesses deliberate malicious firmware modification with high confidence. Initial access and destructive-payload delivery remain inferred. It recommends protected management interfaces, unique passwords and updates (Conclusion). ^v1

## Summary

An unusually large router failure required physical swaps. The report links it to Chalubo activity but does not name the ISP, publish a service-restoration curve, or establish a recovery cost. Read the corrected device-population assessment before using the initial headline.

## Key numbers

- October 25–27 is the attack window, not a three-day restoration time (f1).
- 49% and approximately 179,000 concern scan visibility (f2).

## Methods and limits

No fleet median, most-service date, slowest tail, depot-reflash result, technician throughput, spares ledger or payer. [[Windstream responses on the October 2023 modem outage]] supplies separate provider statements; Lumen's correction still leaves the final replacement total unknown.
