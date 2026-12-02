---
type: "source"
kind: "dataset"
title: "Nosana Explore public API — running jobs by GPU market, 16 October 2026"
author: ["Nosana"]
publisher: "Nosana Explore"
link: "https://dashboard.k8s.prd.nos.ci/api/jobs/running"
accessed: "2026-10-16"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Decentralized GPU capacity and utilization evidence"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Nosana Explore public API — running jobs by GPU market, 16 October 2026

**Provenance.** Direct public endpoints behind [Nosana Explore](https://explore.nosana.com/), captured approximately 2026-10-16 08:48–08:50 UTC. Joined keys from `/api/jobs/running` with `address` in `/api/markets`. Original JSON, derived rows and scripts are in `logs/codex-2-decentral-compute-20261016/golem-nosana-render/`. The summary’s 08:50:04.013 UTC timestamp is processing time, not an endpoint timestamp.

**Who is behind it.** Nosana’s scheduler/indexer and market definitions. No independent GPU inspection, tenant billing audit or useful-inference measurement. Premium/community names are market tiers, not proof of paying clients.

## Facts

- Summing the running endpoint gives 997 jobs: 343 in markets labelled “PREMIUM”, 654 “COMMUNITY”, zero OTHER (original endpoint and market rows, retrieval window above). This counts job states, not leased GPUs. ^f1

| Market class | Premium running jobs | Community running jobs |
|---|---:|---:|
| H100 | 0 | 0 |
| A100 80GB | 13 | 1 |
| A100 40GB | 0 | 10 |
| RTX 5090 | 40 | 7 |
| RTX 4090 | 81 | 32 |
| A6000 | 1 | 31 |
| RTX PRO 6000 Server Edition (CC) | 17 | — |

- Additional dedicated RTX 4090 markets have 29 running jobs; “NVIDIA 8xH100” and “Enterprise 8xA5000” markets each have zero. Original joined market rows, same snapshot. ^f2
- Many market definitions include the URL path “foldingAtHome” in required remote resources. That alone does not identify the tasks running in the counted jobs. [[Nosana spare capacity - Folding at Home and utilization confound]] documents the network’s own background-work programme. ^f3

## Views

- A scheduled RUNNING task is evidence beyond listed inventory, but this API does not establish a one-job/one-GPU relationship or commercial demand. ^v1

## Summary

This snapshot makes scheduler demand observable by GPU market. It shows active A100 and consumer-card markets while H100 markets report no running jobs at capture. The distinction between market names, physical accelerators and customer work remains essential: Nosana explicitly redirects some otherwise unused GPUs to scientific tasks. No commercial-versus-background split was obtained.

## Key numbers

- 997 running jobs; 14 across A100 80GB markets; zero in H100 and Enterprise 8×H100 markets (Facts 1–2/table).

## Methods and limits

Joined raw JSON by market address and checked class labels. Endpoints were fetched separately; a later job-list query returned 996 running tasks, consistent with a changing scheduler. No inference call, billing check, hardware audit or unique-GPU join. Do not label 997 as rented GPUs.
