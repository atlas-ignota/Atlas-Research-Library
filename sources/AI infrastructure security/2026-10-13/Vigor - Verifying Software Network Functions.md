---
type: source
kind: paper
title: "Verifying software network functions with no verification expertise"
author: ["Zaostrovnykh, Arseniy","Pirelli, Solal","Iyer, Rishabh","Rizzo, Matteo","Pedrosa, Luis","Argyraki, Katerina","Candea, George"]
issued: 2019-10-27
publisher: "Proceedings of the 27th ACM Symposium on Operating Systems Principles"
link: "http://dx.doi.org/10.1145/3341301.3359647"
doi: "10.1145/3341301.3359647"
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
accessed: 2026-10-13
tier: 2
areas: ["AI infrastructure security"]
topics: ["Formal verification of AI infrastructure","Formal verification of cloud isolation and control components"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Verifying software network functions with no verification expertise

**Provenance.** Vigor’s primary SOSP 2019 paper, found through verified driver/network-function searches. Read [author PDF](https://vigor-nf.github.io/vigor-paper.pdf), abstract and §§4,6.2,7. DOI metadata verified. Its 2018 NAT-stack predecessor is a different, narrower work, not a separate edition of this paper.

**Who is behind it.** EPFL systems/network researchers; Swiss NSF Starting Grant support. Authors evaluate their prototype. No agent-written implementation was found.

## Facts

- The prototype "can only verify single-threaded NFs" (§7, p.13). It verifies NAT, load balancer, bridge, firewall and traffic policer against Python specifications through relevant driver/DPDK paths (§§4,6). As of 2019; original result and limit. ^f1
- Redistribution notice says "to post on servers or to redistribute to lists, requires prior specific permission and/or a fee." (p.1). As of the retrieved edition; no library full text made. ^f2

- Only approximately "3.5%" of 65K-line DPDK and 18% of the 24K-line Intel driver execute on the selected NF paths (§4, p.6). As of 2019; original path-coverage figures, not whole-driver verification. ^f3

## Views

- Zaostrovnykh and colleagues seek automatic validation of network functions by composing reusable state-library proofs with symbolic execution (§4). Their claim applies to supported functions and assumptions. ^v1

## Summary

Vigor composes VeriFast proofs with KLEE symbolic execution over the used network-function, NFOS, DPDK and Intel 82599ES driver paths. It supplies a formal specification route for operational packet-handling components, rather than solely an abstract packet policy. The verified slice is smaller than the full networking distribution.

Library inference: a network egress filter or gateway for untrusted AI work is a promising bounded customer for this style of verification. The specification must define what is permitted, including state transitions and failure behavior, and the verified path must be the one used at runtime. A verified firewall function can still be bypassed if routing, another device path or configuration changes escape the model.

For a datacenter interconnect, the main research gap is transfer: the prototype’s single-threaded design and supported Intel NIC path do not establish concurrent SmartNIC, GPU RDMA or programmable-switch isolation. It is a foundation to inspect and adapt, not proof that an AI-generated high-performance fabric is safe.

## Key numbers

§4, p.6: only approximately 3.5% of a 65K-line DPDK and 18% of a 24K-line driver were live in the verified path. These are path-selection figures, not coverage of every possible NIC operation.

## Methods and limits

Trusts hardware, compilation, boot/PCI/allocator and verification machinery. Restricted data structures, single threading and no batching (§7).
