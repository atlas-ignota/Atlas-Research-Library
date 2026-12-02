---
type: source
accessed: "2026-10-15"
areas: ["AI infrastructure security"]
topics: ["GPU runtime freezing and state preservation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "LiveR: Fine-Grained Elasticity via Live Reconfiguration for Model Training"
author: ["Liu, Haoyuan","Zhou, Kairui","Qi, Shuyao","Yang, Qinwei","Lin, Shengkai","Zhao, Shizhen","Zhang, Wei"]
issued: "2026-05-21"
publisher: "arXiv"
link: "https://arxiv.org/abs/2605.22014"
arxiv: "2605.22014"
tier: 2
---

# LiveR: Fine-Grained Elasticity via Live Reconfiguration for Model Training

**Provenance.** Read v1 PDF §§4,6–7 after searching2026 multi-node checkpoint alternatives. Sequential bib lookup verified metadata and unretracted status.

**Who is behind it.** Shanghai Jiao Tong University and University of Connecticut authors evaluate their own Megatron-LM/PyTorch extension. Preprint, no independent replication.

## Facts

- "Our physical testbed is limited to 32 GPUs." (§6.7); four A800 80 GB servers connected by 200 Gb/s HDR InfiniBand (§6.1). As of May 2026; original setup/scope. ^f1
- Reconfiguration downtime is "2–6 s" across model sizes (§6.2/Fig.6), excluding background preparation, reported under 60 s on the physical testbed (§7). Same date; original measurement and scope. ^f2
- The design assumes "all participating GPUs remain reachable during the bounded transfer window" (§4.1). Same date; original premise; critical transfer follows a drained iteration boundary. ^f3
- The1,024-GPU/70B result is "Simulated reconfiguration time" (Fig.11):about 11 s versus 565 s. Same date; original calibrated simulation, not physical measurement. ^f4

## Views

- Liu and colleagues argue preparing a replacement runtime in parallel and moving tensors directly avoids storage-backed restart. Their guarantee is scoped to planned/warned elasticity, not sudden loss or hostile refusal. ^v1

## Summary

LiveR prepares new process groups while training continues, then streams and reshapes model tensors, optimizer state and required accumulators into a new TP/PP/DP layout. Existing processes survive and the runtime changes topology at a consistent iteration boundary after in-flight work drains. Old communicator resources are reclaimed afterward.

This is useful evidence for preserving useful training state with seconds of visible interruption. It is not arbitrary execution-state capture or a durable checkpoint. Successful migration depends on cooperating instrumented workers and reachable source GPUs throughout transfer. Unexpected loss before completion falls back to the most recent durable checkpoint.

The scope of scale and timing needs care. Physical tests cover four hosts/32 GPUs. Larger1,024-GPU claims use a simulator calibrated to that testbed. Preparation is intentionally excluded from the short critical-path downtime. The baseline also skips saving a new checkpoint and instead reloads an existing one, so it is not a full new-save-plus-restart comparison.

Reporting is internally inconsistent: §6.2 gives2–6 s, §6.8 approximately 7 s, and §6.5's seven minutes over 47 events implies about 8.9 s/event. The projected90–150 s preparation interval at scale is described as fitting two minutes even though its upper end exceeds that window. These are reasons to retain scoped figures rather than one unqualified headline.

## Key numbers

- Four physical hosts/32 GPUs;2–6 s downtime and <60 s physical preparation, ^f1–f2.
- §7:state transfer about 2–4 s for models up to 30B; metadata switch <0.5 s (§6.3).
- Fig.11: 1,024-GPU11 s result is simulation, ^f4.

## Methods and limits

Megatron/PyTorch prototype, four A800 servers. No hostile host, inference session, raw microstate or immutable evidence study. Simulator agreement within5% on the small testbed does not validate large-scale extrapolation.
