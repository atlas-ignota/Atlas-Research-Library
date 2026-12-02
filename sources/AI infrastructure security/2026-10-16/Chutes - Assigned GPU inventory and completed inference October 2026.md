---
type: "source"
kind: "dataset"
title: "Chutes public GPU inventory and inference utilization snapshot — 16 October 2026"
author: ["Chutes Global Corp"]
publisher: "Chutes API"
link: "https://api.chutes.ai/nodes/"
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

# Chutes public GPU inventory and inference utilization snapshot — 16 October 2026

**Provenance.** Direct public API capture on 2026-10-16 at 08:50:50–08:50:59 UTC; retrieved node inventory, hardware map, public deployments and capacity logs. Original responses and hashes are in `logs/codex-2-decentral-compute-20261016/bittensor-io/`. Companion endpoints: [utilization](https://api.chutes.ai/chutes/utilization), [supported GPUs](https://api.chutes.ai/nodes/supported), [public chutes](https://api.chutes.ai/chutes/?limit=1000).

**Who is behind it.** Chutes operates the inference platform; its [official documentation](https://docs.chutes.ai/) identifies it as Bittensor Subnet 64. These are its scheduler/database reports, not an independent hardware census. The observation covers this service, not all Bittensor subnets.

## Facts

- `/nodes/` reports the fields “provisioned” and “idle”, with these counts (original dataset, 08:50:50.269 UTC). ^f1

| Reported GPU class | Provisioned | Idle |
|---|---:|---:|
| H200 | 392 | 1,794 |
| RTX PRO 6000 | 207 | 204 |
| B200 | 32 | 641 |
| B300 | 32 | 64 |
| All other classes | 0 | 1,010 |
| Total | 663 | 3,713 |

- The public [node-router code](https://github.com/chutesai/chutes-api/blob/main/api/node/router.py), `_list_nodes_compact`, defines provisioned through an association with the table named “instance_nodes”. It does not require that instance to be active or verified. The detailed response links 661 of 663 provisioned node records to verified instances and 656 to instances with activation timestamps; neither figure independently proves chip activity. Original code and response read in this session. ^f2
- Joining public chute IDs with the latest capacity log at `2026-10-16T08:48:40.834778` gives the named models below. “completed_requests_1h” is service-reported completed calls, not a model-identity test; allocations use active instance count × requested GPU count. ^f3

| Public model name | Active requested allocation | Completed requests / previous hour |
|---|---|---:|
| DeepSeek-V3.2-TEE | 8 × 8 H200 | 13,146 |
| Qwen3.5-397B-A17B-TEE | 9 × 8 H200 | 6,342 |
| Kimi-K2.6-TEE | 15 × 8 H200 | 7,418 |
| GLM-5.2-TEE | 4 × 8 B200 | 3,415 |
| Kimi-K3-TEE | 4 × 8 B300 | 1,737 |

- The DeepSeek row reports “utilization_1h” of 0.35162484296996577, or 35.16%; this is a capacity-log scheduler metric, not demonstrated NVIDIA SM duty cycle. Original API log, same timestamp. ^f4

## Views

- Provisioned inventory, active requested allocation and completed calls have distinct meanings. Their combination is stronger service evidence than listed GPU supply, but does not independently authenticate weights, clients or physical devices. ^v1

## Summary

Chutes exposes both assigned hardware-class records and completed requests to named large models. Most assigned nodes in this capture are H200s. Idle inventory is much larger, and assigning it all to usable, simultaneously connected frontier inference would overstate the observation. Public deployments omit private chutes; requested allocation totals also need not equal the inventory’s association count.

## Key numbers

- 663 provisioned and 3,713 idle node records; DeepSeek-V3.2 reports 13,146 completed requests in one hour (Facts 1/3).

## Methods and limits

Inspected raw records and defining source code; joined by chute_id and checked GPU selectors against supported hardware. H200 memory is reported as 140 GB by the hardware map, not the selector’s 16 GB admission minimum. Separate calls update asynchronously. No paid-demand split, physical audit, model challenge, attestation verification or inference request was performed. TEE suffixes are service labels, not independently checked assurances.
