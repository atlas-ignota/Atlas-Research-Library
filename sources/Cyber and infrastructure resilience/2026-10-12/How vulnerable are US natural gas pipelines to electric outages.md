---
type: source
kind: paper
title: "How vulnerable are US natural gas pipelines to electric outages?"
author: ["Smillie, Sean", "Morgan, M. Granger", "Apt, Jay"]
issued: 2023-03
publisher: "The Electricity Journal"
link: "http://dx.doi.org/10.1016/j.tej.2023.107251"
doi: "10.1016/j.tej.2023.107251"
license: "CC BY 4.0"
accessed: 2026-10-12
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Gas and telecommunications during prolonged blackouts"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# How vulnerable are US natural gas pipelines to electric outages?

**Provenance.** Open journal article; read author-hosted published PDF, especially pp.1–3, 5 and 7, following the Texas gas-dependence literature. [Open edition](https://static1.squarespace.com/static/5c8915bc7eb88c728bc50f83/t/644e4da52b9ea93f31605ebe/1682853287259/2023Apr_Electricity%2BJournal_How%2Bvulnerable%2Bare%2BUS%2Bnatural%2Bgas%2Bpipelines%2Bto%2Belectric%2Boutages.pdf). DOI and retraction status verified with bib on 2026-10-12 (not retracted; bib gives the issue date as 2023-03, while the article was available online 1 April 2023). Full text: How vulnerable are US natural gas pipelines to electric outages - Full text.

**Who is behind it.** CMU energy-policy researchers; CEIC/CEDM and NSF support; no competing interests declared (p.7).

## Facts

- Inventory finds roughly 10% electric or mixed stations, including "7% having all-electric drivers" (p.3, §2.2). Original analysis of 2008–2020 records, published 2023. ^f1
- Typical backup serves "auxiliary demands such as control systems, lighting, and cooling fans" (p.1). Repeats [FERC/NERC 2021](https://ferc.gov/media/february-2021-cold-weather-outages-texas-and-south-central-united-states-ferc-nerc-and), whose targeted excerpts were read. This does not establish compressor-motor backup. ^f2
- Florida simulations show pressure decline after 3–8 hours, sharper deterioration "beginning after 13–34 h" unless withdrawals fall (p.5, Figure 4). Original modeled results, 2023; not observed nationwide endurance. ^f3

## Views

- Authors recommend incorporating electric compressor losses into reliability planning (p.7); modeled contingencies support the recommendation, without a stated confidence interval. ^v1

## Summary

The inventory distinguishes driving power from auxiliaries; Florida modeling evaluates delivery pressure after compressor outages.

Library inference: a restoration plan needs a usable delivery envelope over time, rather than an inventory-volume clock. A station backup generator should be credited only for the loads it actually powers. The acceptance record should separately cover controls, cooling, dehydration, compressor motors, starting equipment and delivery pressure at the generator.

For TQ-7, assess the actual gas path under the intended restoration load sequence. An early small island might consume little gas; adding the next plants may change the pressure trajectory. The engineering test should therefore include the proposed ramp and an alternative ramp if fuel delivery becomes constrained. Require a path that works without external electricity, or explicitly schedule the electrical supplies needed to make it work.

This note establishes neither an all-US collapse time nor a national backup-runtime census. The restoration target should remain conditional until corridor-specific modeling and facility evidence support it.

## Key numbers

- About 10%: §2.2/p.3; station count, not gas throughput.
- 3–8 and 13–34 hours: Figure 4/p.5; modeled pressure transitions in the studied system.

## Methods and limits

Consumption-based inventory and hydraulic modeling; major interstate systems plus California additions. Commercially collated input data limit reproduction. No universal upstream coverage or measured backup runtime.
