---
type: "source"
kind: "report"
title: "Final Notice: Citigroup Global Markets Limited"
author: ["Financial Conduct Authority"]
issued: "2024-05-17"
publisher: "Financial Conduct Authority"
link: "https://www.fca.org.uk/publication/final-notices/citigroup-global-markets-limited-2024.pdf"
accessed: "2026-10-17"
tier: 1
areas: ["AI security and control"]
topics: ["Financial trading controls, override and independent verification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Final Notice: Citigroup Global Markets Limited

**Provenance.** Primary final notice discovered while following later FCA enforcement. Read notice action and incident/control reconstruction, especially pp.15–19. Document dated 17 May 2024; FCA announcement published 22 May. Numbers below come from prose, not the flattened flow table.

**Who is behind it.** FCA’s settled enforcement findings against CGML, with £27,766,200 penalty after a 30% settlement discount (§§1.1–1.2, p.1). The parallel PRA proceeding is separate; not independently read here.

## Facts

- A wrong input field converted an intended US$58m sale into a US$444bn basket of 349 stocks (§4.26, p.15); the source calls it an "erroneous Index order" (§4.40, p.18). Original reconstruction for 2 May 2022. These are initial instruction notionals, not market executions. ^f1
- The described execution interval is "Between 08:56:40 and 09:10:30" (§4.35, p.17): calculated elapsed time 13m50s. At 09:07 the trader recognized abnormal exposure, then cancelled "After several attempts" (§4.40, p.18). Original event times; neither interval measures propagation of a dedicated kill-switch command. ^f2
- Four CitiSmart controls "operated as designed" and suspended 242 orders, US$163bn notional (§4.37, p.17). Another 42 orders, US$24.6bn notional, remained available until full cancellation; US$1.4bn actually executed (§4.38). Original finding, 2 May 2022. ^f3
- The 284 information alerts in the first six seconds "did not block or suspend" orders (§4.36, p.17). Additional monitoring emailed escalation at 09:31 and followed up four hours later (§4.44, p.19), after the trader’s 09:10:30 cancellation. Original event reconstruction. ^f4

## Views

- FCA concludes a basket-wide hard block or the DMA-style average-daily-volume hard block would have prevented the incident (§§4.33–4.34, p.16). It also finds the 15% price-move suspension threshold ineffective and says retaining 5% would have reduced executions (§4.37, p.17). These are regulatory counterfactual assessments, not controlled tests. ^v1

## Summary

The notice traces a manual entry error through algorithmic execution. Some hard blocks prevented orders reaching CitiSmart; four further controls suspended much of the remaining notional. A poorly calibrated control, informational rather than blocking alerts and ineffective monitoring allowed substantial execution before human cancellation. The trader’s several cancellation attempts do not establish that a dedicated kill switch malfunctioned. The 13m50s episode, 09:07 recognition and 09:10:30 cancellation are distinct clocks. Monitoring escalation arrived only after cancellation. Initial basket size, suspended notional and executed value must remain separate.

## Key numbers

13m50s calculated interval (§4.35); 242 suspended/42 without suspension triggers (§§4.37–4.38); US$1.4bn executions, versus US$444bn initial basket (§§4.26,4.38).

## Methods and limits

Single settled enforcement account; no dedicated kill-switch command timestamp, completion benchmark or population rate. Narrative values avoid table-alignment ambiguity.
