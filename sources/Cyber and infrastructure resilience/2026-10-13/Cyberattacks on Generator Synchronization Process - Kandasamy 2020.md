---
type: source
kind: paper
title: "An Investigation on Feasibility and Security for Cyberattacks on Generator Synchronization Process"
author: ["Kandasamy, Nandha Kumar"]
issued: 2020-09
publisher: "IEEE Transactions on Industrial Informatics"
link: "http://dx.doi.org/10.1109/TII.2019.2957828"
doi: "10.1109/tii.2019.2957828"
accessed: 2026-10-13
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Manual grid operation and restoration"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
license: "https://ieeexplore.ieee.org/Xplorehelp/downloads/license-information/IEEE.html"
csl-type: journal-article
bib-checked: 2026-10-13
---

# An Investigation on Feasibility and Security for Cyberattacks on Generator Synchronization Process

**Provenance.** [Author manuscript](https://www.researchgate.net/publication/337854909_An_Investigation_on_Feasibility_and_Security_for_Cyberattacks_on_Generator_Synchronization_Process), uploaded December 2019; experiments/defenses read. Journal edition 2020. Quotes use manuscript pages.

**Who is behind it.** SUTD/iTrust researcher; Singapore NRF award NRF2014NCR-NCR001-40. Current bibliographic and retraction status is recorded in frontmatter; this organizer did not rerun those checks.

## Facts

- Two generators rated "10KVA each" are motor-driven (§V, p.6). Original laboratory hardware, 2019 manuscript. ^f1
- Altered control logic reportedly delays synchronization "more than 1.5 hours"; normal maximum is "approximately 120 secs" (§V, pp.6–7). Original experimental prose, 2019; not a field outage. ^f2
- Direct local detector was not tested: "did not implement the detection in IEDs" (§VI-A, pp.7–8), owing to proprietary software. Implemented alternatives monitor network-supplied measurements. ^f3

## Views

- Kandasamy proposes phase-progress monitoring and local physical measurements; prototype detector, no quantified restoration guarantee. ^v1

## Summary

Generator availability can be denied while safe-connection interlocks remain intact. Detection alarms require a separate operational recovery action.

## Key numbers

- Hardware rating and reported timing above; no trial distribution/raw trace supplied.

## Methods and limits

Real testbed plus theory/simulation. Indefinite delay untested for equipment safety. Implemented detectors assume unattacked IEC61850 data; successful defense-led restoration unshown.
