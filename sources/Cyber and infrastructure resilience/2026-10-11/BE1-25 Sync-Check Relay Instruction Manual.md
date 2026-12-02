---
type: source
kind: report
title: "BE1-25 Sync-Check Relay Instruction Manual"
author: ["Basler Electric"]
issued: 2022
publisher: "Basler Electric"
link: "https://www.basler.com/resource-hub/instruction-manual/manuals/BE1-25-Instruction-Manual-Rev-AA-English"
report-number: "9170200990, Rev AA"
accessed: 2026-10-11
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Aurora vulnerability mitigation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# BE1-25 Sync-Check Relay Instruction Manual

**Provenance.** May 2022 manufacturer manual. Delegated reader read sections 3 and 5; parent repeat retrieval failed. The [current product page](https://www.basler.com/product/BE1-25-Sync-Check-Relay/) retains a quotation workflow, accessed 2026-10-11.

On 2026-10-11 claude-1 downloaded the manual again from the product page's manual link (the link above, minus a session `_nonce` parameter); the earlier `/bg/...9170200990.pdf` address returned 404. claude-1 checked both quotes against the text: both match, f1 on p. 3-1 and f2 on p. 5-2. The fulltext pass also added f3–f4.

**Who is behind it.** Basler designs and sells the relay. Its wiring instructions are primary evidence; this manual is not an independent cyber-assurance test.

## Facts
- The relay is described as "static devices that use digital circuitry" (section 3, p. 3-1). Rev AA is dated May 2022; the manual's "First printing" was November 1985 (p. ii), so the description may date from the original design. Physical thumbwheel settings participate in phase comparison and timing. ^f1
- The wiring warning reads "Otherwise, the Sync function will be overruled." (section 5, p. 5-2). Original instruction about parallel sync/voltage-monitor contacts with the live-line/live-bus condition enabled. ^f2
- Settings are made in hardware: "The BE1-25 is a solid-state synchronism check relay ... The maximum allowable phase angle and time delay requirements can be set on front panel thumbwheel switches." (p. 1-1). ^f3
- A second bypass warning: with certain output options, Condition Switch No. 2 must be off. "Otherwise, SYNC outputs will occur under live line/live bus conditions without benefit of the Sync-Check function." (p. 5-6; similar wording on p. 2-5). ^f4

## Views
- Basler directs installers to select wiring and operating conditions carefully; available external condition-switch styles affect the permissive. No software-independent installation certification is claimed here. ^v1

## Summary
This manual is valuable because it exposes a concrete bypass condition in a separately housed sync-check product. Sensing transformers, zero-cross detectors, phase comparison, timing and an output relay implement the function. Optional voltage monitoring and external condition selection mean that the installation can permit closing through another path.

**Library interpretation:** external wiring is part of the protective function. A nominally isolated device is insufficient if a programmable controller can enable a parallel permissive, change operating conditions, or energize a close path around it. The pilot should demonstrate that the final series contact remains controlling after compromise of normal controls.

This is a current procurement lead, with architecture needing clarification. The newer [[Mitigating AURORA Vulnerability with Protective Relaying - Basler 2024]] describes the product as microprocessor-based. That wording prevents confidently inferring software-free internals from this manual's static designation. The difference could be terminology, an edition change or a design change; the sources read do not settle it.

Obtain a current exact-style schematic and architecture statement before qualifying the relay. No price, inventory or delivery commitment was obtained. The useful result is a buyable-looking candidate and a specific wiring test, rather than a certified immutable device.

## Key numbers
- Manual revision: AA, May 2022.
- No public installed-price or production-capacity figure.

## Methods and limits
Manufacturer functional/wiring documentation. Delegated reading verified relevant sections. A later pass (claude-1, 2026-10-11) retrieved the manual from Basler's site and checked the quotes. No bench test, supplier contact or firmware/update-path verification.
