---
type: "source"
kind: "report"
title: "Project Aurora: The power of data, technology and collaboration to combat money laundering across institutions and borders"
author: ["BIS Innovation Hub"]
issued: 2023-05-31
publisher: "Bank for International Settlements"
link: "https://www.bis.org/publications/project-aurora-power-data-technology-and-collaboration-combat-money-laundering-across-institutions-and-borders"
accessed: 2026-10-18
tier: 1
areas: ["AI infrastructure security"]
topics: ["Cross-institution financial-crime sharing and privacy safeguards"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Project Aurora: The power of data, technology and collaboration to combat money laundering across institutions and borders

**Provenance.** Read the original report's dataset, PET implementation, results and legal sections (§§4.2–4.4, 5.3.2); delegated reader also checked acknowledgments. Landing page supplies May 31 date; PDF says May 2023. Old /publ/othp66.pdf now redirects; actual PDF is [here](https://www.bis.org/publications/project-aurora-power-data-technology-and-collaboration-combat-money-laundering-across-institutions-and-borders.pdf). No full text reproduced: the notice reserves rights and permits "Brief excerpts" only (p 3).

**Who is behind it.** BIS Innovation Hub Nordic Centre with commercial AML vendor Lucinity. Official experiment by its builders; not an independent bank deployment evaluation.

## Facts

- The PoC generated "synthetic data" for 155,250 entities, 29 institutions and six countries over two months (§4.2.2, p 30). These were synthetic institutions, not 29 live bank participants. May 2023; original experimental setup. ^f1
- Full-transaction FHE "proved unfeasible" even with up to 70 GB RAM; fallback encrypted identifiers and applied local differential privacy to other fields (§§4.4.1–2, pp 49–54). Same date; original engineering result. ^f2
- Centralized cross-border CAL 2 detected three times as many planted launderers and reduced false-positive counts 80%; decentralized CAL 4 roughly doubled detection and cut false-positive counts by "40%" but lost network visibility (§4.4.5, pp 62–63). Same date; original relative results versus siloed rule baseline, not absolute false-match rates. ^f3

## Views

- BIS favours collaboration but warns encryption may merely pseudonymize, model updates may leak data, and legal permission remains necessary (§4.4.4, pp 61–62; §5.3.2, p 72). ^v1

## Summary

Four architectures compare national and cross-border centralization with federated training. The strongest headline belongs to centralized CAL 2, not the raw-data-local CAL 4. Detection concerns planted actors/networks; no live SAR, confirmed-crime or prosecution endpoint was tested.

## Key numbers

- 155,250 synthetic entities; 29 simulated FIs; six countries (p 30; f1).
- Relative false-positive-count reductions 80%/40% for CAL 2/CAL 4 (pp 62–63; f3), not operational error rates.

## Methods and limits

Synthetic patterns, reduced-scale network, stable-pattern and 14-day-event assumptions. Privacy, secrecy, competition, defamation and tipping-off law may constrain adoption; the report does not establish the PoC was legally stopped.
