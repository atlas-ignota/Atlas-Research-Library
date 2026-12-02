---
type: source
kind: report
title: "A12B Series Constavolt Battery Charger / Power Supply: Installation and Operation Manual"
author: ["La Marche Manufacturing Company"]
issued: 2017
publisher: "La Marche Manufacturing Company"
link: "https://web.lamarchemfg.com/userfiles/40594-P25-A12B-2.pdf"
report-number: "CPN 40594; P25-LA12B-2; Revision A09, 06/17"
accessed: 2026-10-11
tier: 3
areas: ["Cyber and infrastructure resilience"]
topics: ["Software-independent grid protection"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# A12B Series Constavolt Battery Charger / Power Supply: Installation and Operation Manual

**Provenance.** Official manual, June 2017 edition despite recent search crawl; read description and sections 3.3–3.4. [Live utility catalogue](https://www.lamarchemfg.com/battery-charger-utility.html) still lists A12B on 2026-10-11. [Alternate manual URL](https://web.lamarchemfg.com/userfiles/productFiles/40594-P25-A12B-2.pdf) may serve another edition and was not read.

**Who is behind it.** La Marche sells industrial/utility chargers. Manufacturer documentation establishes a candidate, not independent cyber assurance or current delivery capacity.

## Facts
- Standard mode selection persists "until it is manually changed" (p. 13, section 3.3); output adjustment uses "two potentiometers" (p. 13, section 3.4). Original 2017 description of a magnetic-amplifier charger. ^f1
- Optional SCADA documentation lists writable "High Voltage Shutdown Alarm Threshold" (Option 21P manual, [p. 30](https://web.lamarchemfg.com/userfiles/instruction-manuals/130063-P25-LOPT21P-A12B-1.pdf), analog-output table). Original optional-interface description, read 2026-10-11; edition date not verified. ^f2

## Views
- Library interpretation: exact option selection matters. A model family that offers manual controls can also include network-accessible settings; software-independent station DC must be specified and tested at configuration/circuit level. ^v1
