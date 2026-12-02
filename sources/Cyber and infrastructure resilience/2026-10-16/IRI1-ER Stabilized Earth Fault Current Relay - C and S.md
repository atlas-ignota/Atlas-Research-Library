---
type: "source"
kind: "report"
title: "IRI1-ER - Stablized Earth Fault Current Relay"
author: ["C&S Protection & Control Ltd."]
publisher: "C&S Electric"
link: "https://cselectric.co.in/wp-content/uploads/2016/05/IRI1-ER.pdf"
accessed: "2026-10-16"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Supply and qualification of independent grid protection"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# IRI1-ER - Stablized Earth Fault Current Relay

**Provenance.** Manufacturer manual, 16 PDF pages, read working-principle, design, settings, application and test sections. Linked by its current IRI1-ER catalogue; upload directory is not treated as publication date. Extracted text 1aabaadf3e43cc4d.txt.

**Who is behind it.** C&S's protection division; primary technical document, with promotional comparisons against older systems. Family-level introduction expressly includes both microprocessor and analog designs.

## Facts
- Specific IRI1-ER input path uses transformer isolation, low-pass and band-pass filters, "then rectified and compared with the set reference value of a comparator" (§5, printed p. 6). Original design description, accessed 2026-10-16. ^f1
- Pickup is set by "DIP-switches" (§6.2, p. 6); reset behavior also uses hardware jumpers (§4.3, p. 5). Original description, same access date. ^f2

## Views
- Library inference: this model is a stronger analog-sensing candidate than a generic static-relay label. The documented topology supports investigation, but does not independently certify the present bill of materials or the whole trip channel. ^v1

## Summary
IRI1-ER supplies restricted-earth-fault protection; IRI1-3ER provides related three-phase differential-current supervision with external stabilizing resistors. These functions broaden the shortlist beyond simple auxiliary contact relays. They do not fill the V/Hz or synchronism-check gaps.

Its manual explains an analog path through comparison and instantaneous trip, and physical pickup settings. Nevertheless, the same range includes microprocessor designs. Exact suffixes matter: neither DIP switches nor membership of the IR family proves a product has no software. Procurement should require the current schematic, component substitutions, reset wiring, and evidence for the particular model supplied.

## Key numbers
- Pickup 5–82.5% of rated current in 2.5% steps: §6.2 p. 6, prose independently readable from the specification tables.
- No lead time, annual production, confirmed unit origin or EOL commitment.

## Methods and limits
Manual description, not teardown or hostile-control testing. Supplier's divisional factory page lists a PMD plant in Noida, India, but that is not a style-specific certificate of origin. Current listing: https://cselectric.co.in/products-solutions/protectionandmeasurementdevices/current-protection/lrl1-er-stublized-earth-fault-current-relay/ .
