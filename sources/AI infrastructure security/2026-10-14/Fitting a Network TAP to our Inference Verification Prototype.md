---
type: "source"
kind: "post"
title: "Fitting a Network TAP to our Inference Verification Prototype"
author: ["Amodo Design"]
issued: "2026-09-15"
publisher: "Amodo Design Notes"
link: "https://amododesign.com/notes/2026-09-15-network-tap-inference-verification/"
accessed: 2026-10-15
tier: 1
areas: ["AI infrastructure security"]
topics: ["AI workload verification and covert compute"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Fitting a Network TAP to our Inference Verification Prototype

**Provenance.** Original engineering report found by tracing network-tap/recomputation implementations. Read the architecture, performance tests, remaining channels and appendices; captured the full public page. [Open-source implementation v0.2.0](https://github.com/Amodo-Design/Inference-Recomputation-Prototype) is linked but was not executed here. This is a separate work from the June and September 2 prototype reports.

**Who is behind it.** Amodo Design builds verification hardware and software and is reporting its own system. The engineering notebook is candid about unresolved problems, but the measurements are developer-run and no independent red team or certification is identified.

## Facts

- A passive optical splitter captures a single isolated prover link; the front-end and verifier share one machine in this setup. The report states "There is no other uplink" (Hardware). September 2026; original lab topology, not an audited production inventory. ^f1
- During about 1 Gbps TCP traffic at 103 kpps, 800 inference requests at concurrency 32 were captured and "subsequently verified successfully" (Performance testing). A separate UDP test reached about 800 kpps. September 2026; original load tests. ^f2
- "Encryption would prevent frame processing entirely" (Further work). The prototype assumes plaintext HTTP/1.1; active enforcement, constrained JSON and closing timing/header channels remain future work. September 2026; original limitation. ^f3
- Unrestricted ARP opcode modulation is estimated at 108 MB/day at 10,000 frames/second; health-check timing at about 8.37 KB/day under a microsecond encoding example (Whitelisted traffic details). These are potential channels, not measured exfiltration throughput. The authors acknowledge "Remaining side channels" throughout. September 2026; original channel calculations. ^f4

## Views

- Amodo considers an active, mutually trusted tap necessary to restrict allowed traffic and block violations rather than merely record them. It expects the identified channels can be reduced, but has not demonstrated their elimination (Caveat; Further work). ^v1

## Summary

This is direct evidence that the proposed chain from network capture to reconstructed requests to inference recomputation has been built. A stripped-down vLLM prover communicates through one monitored link. A frame processor classifies traffic, reconstructs TCP/HTTP inference exchanges and forwards them to an asynchronous verification ledger. Under the tested floods it captured the requests and the downstream verifier accepted them.

The result advances beyond a proxy that voluntarily forwards its own activity. It also establishes a narrower endpoint than inference-only compute verification. The monitor sees a front-end network boundary; it does not show that all GPU cycles were devoted to those exchanges. Wiping, memory accounting, isolated units and control of every communication path would have to establish that additional completeness claim.

The passive design cannot stop disallowed packets reaching their destination. It also leaves real representational and timing freedoms in permitted traffic, including unchecked endpoint bodies and JSON fields. Encryption requires another mechanism for exposing or validating content. An active tap is proposed to constrain and normalize those channels, but has not been built in this report.

Its test demonstrates capture and reconstruction under a 1 Gbps load, with a candid channel analysis. It is not evidence of adversarial security at 400 Gbps, independent physical custody, covert-channel closure, or assurance that no undeclared training occurred. See [[Network Traffic Hashing]] for the separate higher-bandwidth subsystem benchmark.

## Key numbers

- 800 requests, concurrency 32, about 1 Gbps flood; TCP 103 kpps and separate UDP about 800 kpps (Performance testing; f2).
- Required heartbeat every 30 ±5 seconds (Overview).
- Hypothetical channels: 108 MB/day through ARP, about 8.37 KB/day through heartbeat timing (f4). These assume stated encoding/rate choices.

## Methods and limits

One isolated link, passive optical splitter, stripped Ubuntu/vLLM, software frame parsing and asynchronous DiFR verification. Same machine hosts frontend/verifier; no mutually distrustful hardware installation or unrestricted adaptive attacker. Packet loss is logged, while passive capture cannot request retransmission. Does not establish full cluster utilization, data-center-scale topology coverage or production encryption support.
