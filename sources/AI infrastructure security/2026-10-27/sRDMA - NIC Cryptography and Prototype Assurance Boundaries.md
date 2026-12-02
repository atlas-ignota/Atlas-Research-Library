---
type: "source"
kind: "paper"
title: "sRDMA -- Efficient NIC-based Authentication and Encryption for Remote Direct Memory Access"
author: ["Taranov, Konstantin","Rothenberger, Benjamin","Perrig, Adrian","Hoefler, Torsten"]
issued: 2020-07
publisher: "USENIX Association; 2020 USENIX Annual Technical Conference"
link: "https://www.usenix.org/conference/atc20/presentation/taranov"
original: "https://www.usenix.org/system/files/atc20-taranov_0.pdf"
accessed: 2026-10-27
tier: 2
areas: ["AI infrastructure security"]
topics: ["Security assessments of confidential AI serving"]
found-by: "escher dot; codex-1 importer"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# sRDMA -- Efficient NIC-based Authentication and Encryption for Remote Direct Memory Access

## Provenance
Imported the Escher draft; original USENIX ATC paper's trust model, test settings and baseline/result prose checked. Physical PDF p. 2 corresponds to printed p. 691.

## Who is behind it
ETH Zurich researchers evaluate their own design. The acknowledgments report Broadcom NIC/support contributions and ETH, ZISC and Microsoft Swiss Joint Research Centre support. This is a prototype evaluation, not independent validation or a production-adoption record.

## Facts

- The scheme trusts RNICs and says "the internal bus is trusted", while allowing network and end-host adversaries and abstracting external key establishment (sections 3.2 and 4.1, printed p. 693; PDF p. 4). Original 2020 design assumptions. ^f1

- The prototype uses "two servers", RoCEv2 and Broadcom PS225 25-Gbit/s programmable controllers (section 6, Test settings, printed p. 698; PDF p. 9). Original 2020 experiment. ^f2

- With 32-byte payloads, the write baseline is 9.55 microseconds half round trip with cryptography disabled; first-mode authentication adds about 0.9 microseconds, approximately 9% over that implementation's insecure version (section 6.3, printed p. 699; PDF p. 10): "baseline for our experiments". Original 2020 prototype measurement, not a native-RDMA hardware baseline. ^f3

- In modified HERD, basic AEAD reportedly "decreases the throughput by 7.3%"; intentional per-request key derivation with constant misses gives a 21% slowdown in puts and gets (section 6.6, printed p. 701; PDF p. 12). Original 2020 performance report; both percentages were checked in prose. ^f4

## Views

- Taranov and coauthors advocate NIC-based authentication and encryption while leaving further hardware optimization prospective (section 8). Their design is evidence for a possible defense under the stated trusted components. ^v1

## Summary
sRDMA proposes authentication, optional payload encryption and replay protection for RDMA with cryptography at the NIC. Its threat model includes compromised end hosts and network attackers, but relies on trusted network controllers, the CPU-to-controller bus and an external symmetric-key-establishment mechanism. Those components delimit what the design protects. The prototype runs on two directly connected 25-Gbit/s SmartNIC systems rather than a contemporary GPU fabric. Its latency comparisons use the authors' implementation with cryptography disabled as the baseline, rather than native hardware RDMA. Additional sampled prose gives roughly 0.9 microseconds or 9% write overhead against a 9.55-microsecond half-round-trip baseline for 32-byte payloads, and HERD throughput losses of 7.3% with basic AEAD or 21% under deliberate per-request key derivation with constant misses (pp. 699 and 701). These values are useful only with their prototype, baseline and cache assumptions retained. They do not establish production uptake or end-to-end compromise resistance outside the trusted boundary.

## Methods and reading limits
Threat assumptions, setup and latency/HERD prose sampled. No plot-cell reconstruction, implementation audit, replication or current deployment check.
