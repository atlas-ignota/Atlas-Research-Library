---
type: source
kind: paper
title: "Relay Performance Index for a Sustainable Relay Replacement Program"
author: ["Feathers, Aaron", "Mubaraki, Abesh", "Nungo, Ana", "Paz, Nai"]
issued: 2014
publisher: "41st Annual Western Protective Relay Conference"
link: "https://wprcarchives.org/wp-content/uploads/2024/04/Feathers_Aaron_Relay-Performance-Index-for-a-Sustainable-Relay-Replacement-Program_2014.pdf"
accessed: 2026-10-12
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Protective relay reliability and maintenance"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Relay Performance Index for a Sustainable Relay Replacement Program

**Provenance.** PG&E conference study; delegated utility reader examined field data/model, and parent reread §§IV–V. Original work dated 2014; the archive upload is later.

**Who is behind it.** Utility protection/asset-management authors with direct fleet access; renewal planning context.

## Facts
- Fleet approximately 35,000: digital 48%, EM 41%, static 11% (§IV, pp. 2–3). Exact population phrase: "approximately 35,000 relays". Original utility inventory through 2013. ^f1
- In 2008–2013 about 1% failed, about 0.1% produced trips (§V, p. 4); digital made up 90% of reported failures (§X.B, p. 10). Exact endpoint: "safe-mode". Original records; legacy failures explicitly underreported. ^f2
- "EM and SS relay failure rate curves were estimated with conservative assumptions." (p. 10). Original modeling method, 2014. ^f3

## Views
- PG&E advocates targeting replacement using model/age/condition/consequence, rather than age alone; digital diagnostics do not prevent every false trip (§§V–VIII). ^v1

## Summary
PG&E's study is unusually useful because it exposes both fleet composition and the distinction between an observed failure and a resulting trip. Yet it explicitly warns about silent legacy failures and estimates their curves. The apparent predominance of digital failures is therefore not a controlled demonstration of poorer digital reliability.

**Library interpretation:** this is a model for the records a deployment programme should collect, and a warning against treating availability of records as uniform availability of evidence. A relay that alarms immediately can enter the failure register promptly; a defective unmonitored relay may enter much later, if at all. A demand-based dataset and a maintenance-based dataset can consequently produce very different technology rankings without either being fabricated.

A credible comparison needs installation dates, removals, defect discovery dates or intervals, and consequences. It should distinguish retirement for modernization from retirement after failure. Survival projections should be labeled as modeled quantities and should carry assumptions about unobserved failures. Neither a very long projected service life nor a short procurement replacement cycle is equivalent to a measured mean time between failures.

The most useful unit is a complete required protective function. Counting a multifunction numerical device against many single-function legacy units can conceal differences in redundancy and common failure exposure. Record the functions lost per component fault and the remaining backup path. That would make the economic comparison relevant to the hardwired layer actually proposed.

## Key numbers
- Recorded EM 2–3/year versus model 35; static 4–5/year versus model 12 (pp. 12–13). Model counts are not observations.

## Methods and limits
- Fleet/maintenance records; uneven detection, estimated legacy curves and incomplete age records. No unbiased technology ranking.
