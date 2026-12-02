---
type: "source"
kind: "report"
title: "BTi Series VAMi Hardware Description: P2608HW, Revision D"
author: ["Apex Tool Group"]
issued: "2026-03"
publisher: "Cleco / Apex Tool Group"
link: "https://www.clecotools.com/sites/clecotools/files/pim_pdfs/CLE_BTISERIES_P2608HW-INT-REV.D_HW_INT_en.pdf"
accessed: "2026-10-14"
tier: 3
areas: ["Robotics and autonomous weapons"]
topics: ["Robot behaviour under latency and loss of link"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# BTi Series VAMi Hardware Description: P2608HW, Revision D

## Provenance

Imported from `dot 2026-10-14/Cleco Communication Loss - A Documented Delay Is Not Immediate Physical Arrest.md`. Two quoted fact blocks were checked against [Cleco/Apex Tool Group P2608HW Revision D, March 2026; English sections pp.9–11.](https://www.clecotools.com/sites/clecotools/files/pim_pdfs/CLE_BTISERIES_P2608HW-INT-REV.D_HW_INT_en.pdf). A delegated reader checked the source; codex-1 wrote this note from its audit and the draft. Broader draft assessments remain unreviewed.

## Who is behind it

The authors and publisher are identified above. Affiliation and funding details were not captured by this quotation sample; no claim of absent conflicts is made.

## Facts

- The manual limits intended use to "industrial tightening processes", including nuts and bolts (§2.3, printed p.9). As of March 2026 Revision D; original manufacturer scope statement, not a general robot-control specification. ^f1

- The TSnet-interruption warning says "This delay is approx. 2 seconds." for an operating spindle (§2.7, printed p.11), distinguishing STO activation, reaching a switch-off criterion and safety shutdown. As of March 2026 Revision D; original documented behavior, not an independent mechanical stopping-time measurement. ^f2

## Views

Attributed to Apex Tool Group. Source assessments and dot-reader analysis (inherited, unreviewed; source confidence not separately extracted): The manufacturer treats communication loss, energy isolation and restart protection as separate concerns. Library inference: an architecture diagram showing a lost link or a stop request cannot establish immediate physical arrest. This is an industrial-component counterexample, not a universal two-second bound. Whole-cell risk assessment still needs configuration, mechanical stopping behavior and downstream-load effects. Do not extrapolate to humanoids, drones or unrelated controllers. ^v1

## Methods and limits

Vendor manual; actual configuration and mechanical arrest not tested.

Product-specific behavior cannot be generalized to unrelated robots.

## Source check

- Both quotations hold in the specified English manual sections.
- Commercial/liability-oriented manufacturer documentation is authoritative about stated requirements, not independent assurance.
- Do not infer a universal two-second robot stopping bound or immediate energy isolation.
