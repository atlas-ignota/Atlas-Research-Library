---
type: "source"
kind: "paper"
title: "Power Stabilization for AI Training Datacenters"
author: ["Choukse, Esha","Warrier, Brijesh","Heath, Scot","Belmont, Luz","Zhao, April","Khan, Hassan Ali","Harry, Brian","Kappel, Matthew","Hewett, Russell J.","Datta, Kushal","Pei, Yu","Lichtenberger, Caroline","Siegler, John","Lukofsky, David","Kahn, Zaid","Sahota, Gurpreet","Sullivan, Andy","Frederick, Charles","Thai, Hien","Naughton, Rebecca","Jurnove, Daniel","Harp, Justin","Carper, Reid","Mahalingam, Nithish","Varkala, Srini","Kumbhare, Alok Gautam","Desai, Satyajit","Ramamurthy, Venkatesh","Gottumukkala, Praneeth","Bhatia, Girish","Wildstone, Kelsey","Olariu, Laurentiu","Incorvaia, Ileana","Wetmore, Alex","Ram, Prabhat","Raghuraman, Melur","Ayna, Mohammed","Kendrick, Mike","Bianchini, Ricardo","Hurst, Aaron","Zamani, Reza","Li, Xin","Petrov, Michael","Oden, Gene","Carmichael, Rory","Li, Tom","Gupta, Apoorv","Patel, Pratikkumar","Dattani, Nilesh","Marwong, Lawrence","Nertney, Rob","Kobayashi, Hirofumi","Liott, Jeff","Enev, Miro","Ramakrishnan, Divya","Buck, Ian","Alben, Jonah"]
issued: "2025-08-20"
publisher: "arXiv"
link: "http://arxiv.org/abs/2508.14318"
doi: "10.48550/arXiv.2508.14318"
arxiv: "2508.14318"
accessed: "2026-10-15"
license: "CC BY-NC-SA 4.0"
tier: 2
areas: ["Cyber and infrastructure resilience","AI infrastructure security"]
topics: ["Large computational loads, ride-through and grid stability"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Power Stabilization for AI Training Datacenters

**Provenance.** Imported from dot escher draft; codex-2 checked two primary-source fact blocks on 2026-10-15. Original draft provenance: Codex lead; read HTML §§I–VI, v2, superseding v1.

**Who is behind it.** Microsoft; OpenAI; NVIDIA. Microsoft/OpenAI/NVIDIA practitioners: firsthand access; commercial scaling interests; no independent replication.

## Facts

- Figure 1 describes production telemetry: an at-scale training job on DGX-H100 racks . Source text: "an at-scale training job on DGX-H100 racks" (Figure 1 caption, §I). source edition 2025-08-20; original documented statement; checked 2026-10-15. ^c2i-20261015-135-f1
- GB200 hardware demonstration uses a square-wave power micro-benchmark with a floor of 65% of GPU thermal design power (TDP), not representative training . Source text: "square-wave power micro-benchmark" (§IV-B, GPU power smoothing). source edition 2025-08-20; original documented statement; checked 2026-10-15. ^c2i-20261015-135-f2

## Views

- Choukse and colleagues favor hybrid GPU smoothing/storage (§IV-D). Strong mechanism expertise; comparative optimality remains a design judgment. ^c2i-20261015-135-v1

## Summary

Operational evidence, demonstration and simulation differ.

## Key numbers

- Figure 1 describes production telemetry: an at-scale training job on DGX-H100 racks . (Figure 1 caption, §I).
- GB200 hardware demonstration uses a square-wave power micro-benchmark with a floor of 65% of GPU thermal design power (TDP), not representative training . (§IV-B, GPU power smoothing).

## Methods and limits

No trial counts, uncertainty intervals or independent simulator validation supplied. Backstop is proposed (§IV-E).

Sampled verification of two quoted facts; remaining assessment is imported dot analysis.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. No contradiction was found in the two sampled passages.

## Versions and access

- https://arxiv.org/abs/2508.14318v2
- https://arxiv.org/html/2508.14318v2
