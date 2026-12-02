---
type: "source"
kind: "paper"
title: "Secure and Efficient RDMA NIC Cryptography Offloading for Memory Disaggregation"
author: ["Yoon, Wonsup","Moon, Sue"]
issued: 2025-11-24
publisher: "Proceedings of the ACM on Networking"
link: "https://doi.org/10.1145/3768991"
doi: "10.1145/3768991"
original: "https://yoon.ws/publication/secure-rdma-conext25.pdf"
edition: "Proc. ACM Netw. 3, CoNEXT4, Article 44; printed December 2025"
accessed: 2026-10-27
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Security assessments of confidential AI serving"]
found-by: "escher dot; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Secure and Efficient RDMA NIC Cryptography Offloading for Memory Disaggregation

## Provenance
Imported the Escher draft; author-hosted final ACM paper checked in design, testbed and performance discussion. DOI metadata gives online issue date 2025-11-24; the printed volume identifies December 2025, kept as the edition rather than overwriting the verified issue date.

## Who is behind it
Wonsup Yoon and Sue Moon are systems researchers associated with UT Austin and KAIST; the paper says the work was done at KAIST and acknowledges Korean NRF/MSIT funding. They evaluate their own design. Performance measurements are not independent cryptographic assurance.

## Facts

- The design uses AES-XTS and CRC64, then "encrypts the data along with the checksum" (sections 2 and 3.1, printed p. 44:4; PDF p. 4). Original published design, 2025. ^f1

- The testbed connects compute and memory nodes with a "100 GbE Ethernet link" and ConnectX-6 Dx controllers; the case study adds a load generator (section 5, printed p. 44:7; PDF p. 7). Original experimental setup, 2025. ^f2

- For the 4-KB operations in Figure 4, the VAES CPU implementation reports "23% and 13% better mean latency" than RNIC offload for READ and WRITE respectively (section 5.1, printed p. 44:8; PDF p. 8). Original performance report, 2025; values checked in prose, not inferred from plot cells. ^f3

- The VAES baseline "relies on AVX2 only", because the case-study systems lack AVX-512 support (section 4.1, printed p. 44:6; PDF p. 6). Original baseline description, 2025. ^f4

## Views

- Yoon and Moon argue that useful RNIC-offload gains require overlapping computation and cryptography. Their discussion calls CRC protection against accidental loss while making stronger claims for encrypted checksums (section 6); those remain author claims, not adversarial validation by this import. ^v1

## Summary
The paper examines whether hardware cryptography offload actually improves disaggregated-memory applications. Its design encrypts both data and a CRC64 checksum using RNIC AES-XTS operations. The reported testbed is a two-node 100-GbE setup, with another load generator for the application case. The performance discussion finds that naive offload can lose to CPU cryptography and motivates overlapping offload with useful computation. Additional sampled prose reports that, for 4-KB operations, the VAES CPU baseline has 23% and 13% mean-latency advantages for READ and WRITE respectively (section 5.1, p. 44:8); its CPU baseline uses AVX2 rather than AVX-512 (section 4.1, p. 44:6). These are phase- and baseline-specific performance comparisons. They do not by themselves validate the integrity mechanism or establish replay resistance, compromised-host protection, GPU-fabric applicability or production adoption. This is useful defensive-performance evidence with an explicit separation between measured application behavior and claimed security properties.

## Methods and reading limits
Selected design, baseline, testbed, result prose, discussion and funding checked. Figures, code and adversarial tests not independently audited. Full text uses the CC BY 4.0 author-hosted final edition.
