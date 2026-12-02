---
type: "source"
kind: "paper"
title: "Cyber-Physical Systems on the Megawatt Scale: The impact of battery control on grid frequency stability"
author: ["Hartmann, Carsten","De Din, Edoardo","Carta, Daniele","Middelkoop, Florian","Neubauer, Arndt","Kruse, Johannes","Oberhofer, Ulrich","Jumar, Richard","Schäfer, Benjamin","Pesch, Thiemo","Benigni, Andrea","Witthaut, Dirk"]
issued: "2025-10-10"
publisher: "arXiv"
link: "http://arxiv.org/abs/2510.09862"
arxiv: "2510.09862"
license: "arXiv perpetual non-exclusive license"
accessed: "2026-10-14"
tier: 3
areas: ["Cyber and infrastructure resilience"]
topics: ["Distributed energy resource compromise and grid stability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Cyber-Physical Systems on the Megawatt Scale: The impact of battery control on grid frequency stability

## Provenance

Imported from `dot escher 2026-10-14/Cyber-Physical Systems on the Megawatt Scale - Battery Control and Grid Stability.md`. Two quoted fact blocks were checked against [arXiv v1, 2025-10-10; section VII and Figure 7](https://arxiv.org/html/2510.09862v1). The importer read the cited passages.

## Who is behind it

Researchers at Jülich, KIT, Cologne and RWTH Aachen, with a TenneT coauthor, report grid and campus measurements. Relevant power-system expertise and local equipment access; wider attribution remains their inference.

## Facts

- UPS battery-current peaks recur at minute intervals and are attributed to self-tests, "as confirmed by the manufacturer" (§VII). Original local measurement account, published 2025-10-10; the manufacturer's confirmation is reported by the authors, not independently inspected. ^f1

- For the Building 3 UPS, enabling NTP increased daily waveform drift to "approximately 5-7 seconds per day" (§VII, Figure 7). Original experiment comparing operation before and after 2024-10-08, reported 2025-10-10. This is one controller's behavior. ^f2

## Views

Hartmann and colleagues recommend offsetting or randomizing battery self-tests (§VIII), reasoning that synchronized demand can compound frequency disturbances as inertia falls. They explicitly allow other contributors; no probability or confidence interval for future grid failure is supplied. ^v1

## Methods and limits

Fourier analysis and campus measurements identify a local physical mechanism. Global battery attribution is less direct; no malicious-control experiment, blackout or deployed mitigation comparison was demonstrated.
