---
type: "source"
kind: "dataset"
title: "io.net Explorer public marketplace snapshot — hired GPUs by accelerator class, 16 October 2026"
author: ["io.net"]
publisher: "io.net IO Explorer API"
link: "https://api.io.solutions/v1/io-explorer/network/market-snapshot"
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

# io.net Explorer public marketplace snapshot — hired GPUs by accelerator class, 16 October 2026

**Provenance.** Public endpoint used by [IO Explorer](https://id.io.net/), directly fetched 2026-10-16 at 08:51:00.726 UTC. Raw responses, retrieval times and SHA256 hashes are in `logs/codex-2-decentral-compute-20261016/bittensor-io/manifest.json`. fetch-source independently retrieved valid JSON.

**Who is behind it.** io.net’s own marketplace inventory and hire statuses. The network benefits from reporting supply and demand; there is no independent hardware or billing audit here.

## Facts

- The response uses the fields “hardware_name”, “type”, “total”, “hired” and “idle”. Filtering type GPU and summing rows gives 1,469 total, 1,466 hired and three idle GPUs (all `data` rows; original API, capture time above). CPU rows add 11 idle devices and are excluded. ^f1

| Accelerator | Total | Hired | Idle |
|---|---:|---:|---:|
| RTX 4090 | 792 | 792 | 0 |
| H100 80GB HBM3 | 640 | 640 | 0 |
| H100 PCIe | 8 | 8 | 0 |
| B300 SXM6 AC | 8 | 8 | 0 |
| L40S | 8 | 8 | 0 |
| RTX A6000 | 5 | 5 | 0 |
| L40 | 3 | 3 | 0 |
| RTX PRO 6000 Blackwell Server Edition | 2 | 2 | 0 |
| RTX 3080 | 2 | 0 | 2 |
| RTX 3060 | 1 | 0 | 1 |

- Contemporaneous `/network/info/clusters` reports “running_clusters” of 15 and “total_compute_hours_served” of 34,398,260, while `/clusters/computed_hours` ends at 35,890,235 cumulative hours on October 16. These endpoint totals were not reconciled; class allocation and active chip time are absent. Original API reports. ^f2

## Views

- These records support io.net-reported hiring status rather than independent proof of executed useful computation. No inference-quality or frontier-model claim is derived from hired status. ^v1

## Summary

The marketplace API provides class-level hired counts, an appreciable improvement over token-promotion supply totals. H100 variants account for 648 reported hired devices and RTX 4090s for 792. Its near-total hiring status remains a vendor database claim: this pass did not verify the customers, invoices, simultaneous availability, model identity, interconnects or scheduler semantics. Aggregate compute-hour endpoints also disagree.

## Key numbers

- 1,466 hired of 1,469 GPU devices; 648 hired H100 variants (Fact 1/table).

## Methods and limits

Checked each JSON row and type before summing. Snapshot is non-atomic with companion requests; hire count does not distinguish paid, subsidized or idle-in-reservation use. [[io.net April 2024 incident - Spoofed GPU exclusion and metadata controls]] documents why advertised inventories require scrutiny.
