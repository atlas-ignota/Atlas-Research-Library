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
title: "SHIFT: Exploring the Boundary of RDMA Network Fault Tolerance"
author: ["Lin, Shengkai","Zhou, Kairui","Zhang, Hongtao","Wu, Yibo","Pan, Yi","Yang, Yihan","Yang, Qinwei","Zhang, Wei","Krishnamurthy, Arvind","Zhao, Shizhen"]
issued: "2025-12-11"
publisher: "arXiv"
link: "https://arxiv.org/abs/2512.11094"
arxiv: "2512.11094"
tier: 2
---

# SHIFT: Exploring the Boundary of RDMA Network Fault Tolerance

**Provenance.** Read v2 PDF §§3,5 and Table3; latest edition dated2026-02-26. bib verifies current title/authors and original submission date. Earlier title: SHIFT: An RDMA Failure-Resilient Layer for Distributed Training. Same work, not separate evidence.

**Who is behind it.** Shanghai Jiao Tong, Washington, Wisconsin-Madison and Connecticut researchers. Authors evaluate their fault-tolerance layer; synthetic failure injection, not adversarial isolation.

## Facts

- Testbed is "two servers", each with two P100s and two100 Gb/s ConnectX-5 NICs using RoCEv2 (§5). As of February 2026 edition; original setup, not an InfiniBand experiment. ^f1
- Disabling an RNIC after "2000 seconds" of GPT2-124M training gives Table3 total slowdowns919 s without SHIFT,0 s with idle backup,37 s with busy backup followed by rescheduling (§5.2). Same date; original measurements. ^f2
- SHIFT must be disabled for "NCCL LL/LL128" (§4), whose retry semantics it cannot safely support. Same date; original limitation. ^f3

## Views

- Lin and colleagues argue an RDMA resilience layer can continue training through network anomalies until a checkpoint. Evidence is a small prepared testbed with backup connectivity. ^v1

## Summary

SHIFT interposes on RDMA operations to recover certain network failures while preserving application progress. The paper identifies operation-ordering and retry boundaries, explaining why some notification patterns cannot be retried safely. Its supported PyTorch/NCCL training can move traffic to a backup NIC and continue, rather than necessarily hanging or aborting after a failed rail.

The training experiment disables one NIC at a known point. Without SHIFT, rollback and rescheduling cost919 s. With an idle backup, the reported total slowdown is zero; with a busy backup, training continues until the next checkpoint and then reschedules, costing37 s. This directly weakens the assumption that cutting one interface stops a multi-homed workload.

These are recovery results, not measurements of switch-command propagation or verified isolation. The paper uses both host-interface shutdown and switch-management failure injection in its evaluation, but its fallback microbenchmark clock begins at a failed work completion, omitting failure-detection delay. Its RoCE fabric also differs from InfiniBand/NVLink control semantics.

For containment, all alternative paths must be in scope and externally verified. The surviving application's preserved progress does not imply an immutable forensic image; SHIFT aims to keep executing.

## Key numbers

- Two hosts/four P100s; two NICs per host;100 Gb/s, ^f1.
- Table3: 919/0/37 s slowdown under different backup conditions, ^f2; do not label as halt time.
- §5.2:batch 8, checkpoint once/epoch; injected failure at about 1.78 epochs.

## Methods and limits

Prepared PyTorch 2.0.1/NCCL 2.19, RoCEv2 testbed. No malicious workload, full multirail isolation or large fleet measurement; unsupported operation patterns explicitly identified.
