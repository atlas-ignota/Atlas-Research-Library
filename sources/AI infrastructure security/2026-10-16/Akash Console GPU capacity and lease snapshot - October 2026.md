---
type: "source"
kind: "dataset"
title: "Akash Console public network data — GPU capacity and lease snapshot, 16 October 2026"
author: ["Akash Network"]
publisher: "Akash Console API"
link: "https://console-api.akash.network/v1/network-capacity"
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

# Akash Console public network data — GPU capacity and lease snapshot, 16 October 2026

**Provenance.** Direct public API responses captured on 2026-10-16 at 08:49:37–08:50:39 UTC, following Akash’s [Console API documentation](https://akash.network/docs/api-documentation/rest-api/). Responses and scripts are in `logs/codex-2-decentral-compute-20261016/`. The HTML stats helper returned only Loading; the JSON responses contain actual data.

**Who is behind it.** Akash’s own indexed marketplace data, not an independent hardware audit. Its [GPU Availability Guide](https://akash.network/docs/api-documentation/rest-api/gpu-availability-guide/) calls active resources “Currently leased GPUs”; the API indexes provider information and chain records with different scopes.

## Facts

- `/network-capacity`, `resources.gpu`, returned `"active":252,"pending":4,"available":109,"total":365` (08:49:37 UTC). Original provider-capacity report; not chip busy-time telemetry. ^f1
- `/dashboard-data`, `now`, at source timestamp 08:49:21.364 UTC instead returned `"activeGPU":163` and `"activeLeaseCount":666`; its separate `networkCapacity.activeGPU` was 252. These are different fields in the same response, not a rounding error. No reconciliation was established. ^f2
- `/gpu-prices` reported the class inventory below, using the “total” and “available” fields. Neither field directly gives per-class leased counts. Original API rows, same retrieval session. ^f3

| Class / reported memory and interface | Total | Available |
|---|---:|---:|
| A100 / 80Gi / SXM4 | 200 | 61 |
| H100 / 80Gi / SXM5 | 69 | 3 |
| B300 / 288Gi / SXM6 | 16 | 0 |
| RTX PRO 6000 SE / 96Gi / PCIe | 25 | 9 |
| RTX 3090 / 24Gi / PCIe | 11 | 1 |
| RTX 4090 / 24Gi / PCIe | 3 | 1 |
| RTX 5090 / 32Gi / PCIe | 2 | 0 |
| All classes in this endpoint | 381 | 110 |

## Views

- No independent capacity conclusion is supplied by this dataset. Subtracting available from total would mix pending and possibly differently indexed resources; this note does not label that difference rented capacity. ^v1

## Summary

These snapshots make Akash’s resource claims reproducible but expose three nonidentical denominators: chain-indexed active lease resources, provider-reported active capacity, and priced class inventory. The first two report 163 and 252 GPUs respectively; the third reports 381 total devices, compared with 365 in network capacity. The capture supports a dated account of what Akash reported, not one verified count of usable GPUs.

## Key numbers

- 163 active GPUs in `dashboard-data.now`; 252 active and 365 total in network capacity; 381 total in GPU prices (Facts 1–3).

## Methods and limits

Read raw JSON; checked each class against its own row. No account, lease, payment, inference request, physical-device deduplication or connectivity benchmark. Provider responses can list several GPU models while supplying aggregate active resources, so this pass did not assign those resources to a class. Endpoints were fetched separately and can update asynchronously.
