---
type: "source"
kind: "post"
title: "Network Traffic Hashing"
author: ["Amodo Design"]
issued: "2026-07-03"
publisher: "Amodo Design Notes"
link: "https://amododesign.com/notes/2026-07-03-network-traffic-hashing/"
accessed: "2026-10-14"
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI workload verification and covert compute"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Network Traffic Hashing

**Provenance.** Original Amodo lab notebook, found through implementation searches. Read CPU/DPU benchmarks, real arriving-packet experiments, Tables 1/4/5 and conclusions. Page identifies a Substack crosspost, which is the same work. No benchmark was rerun here.

**Who is behind it.** Amodo builds AI-verification systems and benchmarks candidate components for its own designs. Technical results are unusually detailed, but no independent reproduction, malicious-input security evaluation or procurement quote is supplied.

## Facts

- A dedicated generator feeds actual arriving packets over a "400G DAC link" to a DPDK receiver/hashing loop (Moving Traffic Generation). July 2026; original physical-network experiment, distinct from earlier static-buffer tests. ^f1
- AES-GMAC and SipHash variants sustain the receive baseline for 1,500-byte and larger frames; none keeps up at 64/128/512 bytes on this setup (Table 5). At small frames the generator itself also falls below full line rate. The comparison is the "receive rate". July 2026; original performance measurements. ^f2
- BlueField-3 lookaside AES-GCM throughput "plateaus at roughly 162 Gbit/s" (DOCA section). July 2026; original device-path measurement; the authors attribute the limit to double DRAM transfers. ^f3
- The proposed CPU architecture takes "a 2U server" per link (Hardware Architecture), and the authors discuss regimes with "10k+ links" (Conclusions). July 2026; original architecture estimate, not a deployed-system bill of materials. ^f4

## Views

- Amodo judges CPU hashing feasible but too bulky for some regimes, and expects FPGA/ASIC approaches may be needed. Those implementations and 800G/1.6T readiness remain future work. ^v1

## Summary

This report tests a practical burden hidden by the phrase network tapping: the copied bytes still need processing, cryptographic commitment and storage. At high rates, packet count matters as well as payload bandwidth. A server that hashes large memory buffers quickly may fail when it must receive and initialize a hash for every short Ethernet frame.

The engineers first benchmark algorithms in memory, then move to actual packet reception through DPDK. Separating the traffic generator from the hashing server resolves one confound, but minimum-sized frames remain difficult to generate and process at full rate. For larger frames, some CPU algorithms keep up with the measured receive baseline. The BlueField offload route does not deliver the hoped-for compact implementation because its exposed API requires costly memory movement.

The results therefore support both feasibility and an infrastructure concern. Existing hardware can implement an important subsystem, but copying it across thousands of links may require substantial space, power and equipment. The report does not estimate the resulting system dollar cost, nor demonstrate a secure tamper-evident hashing appliance.

The report's prose sometimes uses cores and threads loosely around hyperthreading; Table 5 and the detailed discussion need reconciliation before sizing purchases. Performance tests do not establish keyed-hash security, key custody, nonce management or completeness of the set of observed links. See the separate 1 Gbps [[Fitting a Network TAP to our Inference Verification Prototype]] for integrated capture and recomputation.

## Key numbers

- Target 400 GbE; good receive-baseline behavior at ≥1,500-byte frames; failures at 64/128/512 (f1–f2).
- BlueField-3 lookaside path approximately 162 Gbit/s (f3).
- 32 physical EPYC 9354P cores/64 logical threads; per-link CPU architecture uses roughly one 2U server (Hardware; f4).
- Table 1 estimates 32-byte digest storage at about 90 TB/day for 1,500-byte traffic at 400 GbE; storage estimate, not measured archival operation.

## Methods and limits

Static-memory versus NIC/DPDK benchmarks, multiple packet sizes and worker allocations. Source-IP variation spreads flows across queues; realism for frontier traffic remains open. No complete independent installer, protected key store or line-rate full-scheme assurance. Chosen algorithms' security suitability needs separate review.
