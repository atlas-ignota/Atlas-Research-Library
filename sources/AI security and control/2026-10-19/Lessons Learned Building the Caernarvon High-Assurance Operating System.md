---
type: source
kind: paper
title: "Lessons Learned: Building the Caernarvon High-Assurance Operating System"
author: ["Karger, Paul A.", "McIntosh, Suzanne K.", "Palmer, Elaine R.", "Toll, David C.", "Weber, Samuel M."]
issued: 2011-01
publisher: "IEEE Security & Privacy Magazine"
link: "http://dx.doi.org/10.1109/MSP.2010.169"
doi: "10.1109/msp.2010.169"
report-number: "IBM RC25035 (W1008-039), 2010-08-11 manuscript"
accessed: 2026-10-19
license: "https://ieeexplore.ieee.org/Xplorehelp/downloads/license-information/IEEE.html"
tier: 2
areas: ["AI security and control"]
topics: ["Cost and effort of high-assurance software development"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Lessons Learned: Building the Caernarvon High-Assurance Operating System

**Provenance.** `bib` verified journal version; read the differently titled August 2010 IBM report through its [author upload](https://www.researchgate.net/publication/224193393_Lessons_Learned_Building_the_Caernarvon_High-Assurance_Operating_System). [IBM PDF](https://dominoweb.draco.res.ibm.com/reports/RC25035.pdf) timed out. Locations below refer to report pages. Full author names follow its byline.

**Who is behind it.** IBM project researchers describe their own development; absolute spending is withheld.

## Facts

- The authors estimate "relative costs" over four years: OS development/documentation 44%, testing 24%, formal modeling 10%, vulnerability analysis 9%, software-plus-hardware evaluation 7%, hardware documentation 6% (p.7). Original retrospective estimates, 2010; not audited category totals. ^f1
- Approximately "47,000 lines of code" (p.7); new/extended tools required multiple person-years (§5). Original scale/effort account, 2010; no currency-per-LOC calculation is possible. ^f2
- EAL7 is "targeted" (p.1); the paper does not establish completed OS certification. ^f3

## Views

- Authors favor committing to high assurance early; tooling overhead is material. ^v1

## Summary

Evaluation is only one spending category. Formal modeling coexists with substantial testing and documentation, so the 7% evaluation share cannot price the whole assurance programme. Four years is the accounting window, not a reported schedule overrun.

## Key numbers

- Evaluation 7%; formal modeling 10% (^f1).

## Methods and limits

Self-estimated shares; absolute costs confidential; certification completion unverified.

## Full-text availability

The report's "Limited Distribution Notice" says distribution "should be limited to peer communications and specific requests" (cover). No full text made; the bibliographic policy link is not an open reuse licence.
