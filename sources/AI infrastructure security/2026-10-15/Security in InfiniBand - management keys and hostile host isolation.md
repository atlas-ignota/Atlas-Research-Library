---
type: source
accessed: "2026-10-15"
areas: ["AI infrastructure security"]
topics: ["GPU runtime freezing and state preservation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "webpage"
title: "Security in InfiniBand"
author: ["NVIDIA"]
publisher: "NVIDIA InfiniBand - Security Overview and Guidelines"
link: "https://networking-docs.nvidia.com/nvidiainfinibandsecurityoverviewandguidelines/security-in-infiniband"
tier: 2
---

# Security in InfiniBand

**Provenance.** Read Partitioning Key, Management Key, Key Lease Period, Key Protect Bit and SMP Firewall/SMP Blocker. Found while checking whether network isolation survives a compromised compute host.

**Who is behind it.** NVIDIA's security guidance for its own networking stack. Vendor statements about what hardware blocks are not independently tested here.

## Facts

- P_Key enforcement excludes "SMP MADs" (§Partitioning Key). As of 2026-10-15; original security specification. ^f1
- M_Key protection levels2/3 check every management command; level0 can expose the key through GET (§Key Protect Bit), described as "Full protection provided" for 2/3. Same date; original setting semantics. ^f2
- Management-key lease expiry can remove protection after no SM response; "If set to 0, the lease period is infinite." (§Key Lease Period). Same date; original recovery/security tradeoff. ^f3
- Bare-metal root resistance additionally requires "Secure Host" to stop host alteration of configuration TLVs (§SMP Firewall). Same date; original recommendation. ^f4

## Views

- NVIDIA recommends management authentication and firmware-backed SMP filtering against subnet-manager impersonation. These are configuration requirements; effectiveness and containment latency were not measured. ^v1

## Summary

InfiniBand partitioning is not simply a host software label. The SM programs partition attributes in HCA hardware and, when configured, the neighboring switch. Hardware checks determine allowed traffic. But management datagrams have separate authorization rules, so ordinary data-plane membership does not by itself secure the administration path.

The key-protection setting and lease behavior matter under host compromise. Some settings permit reading an M_Key without authentication; a finite recovery lease can relinquish protection if management becomes unavailable. The guide also describes a firmware SMP firewall and a Secure Host option that prevents bare-metal tenants with root access from undoing relevant configuration.

Switch-side isolation can be an independent enforcement domain only if these prerequisites actually hold and the responder controls the management authority. A workload's inability to modify a hardware table is not the same as a compromised host being unable to reach or impersonate management. The guide does not test either adversarial scenario, supply isolation completion times or show that cutting an IB partition stops local computation. All rails and separate storage/management networks remain separate scope questions.

## Key numbers

-16-bit P_Key; M_Key protection levels0/1/2/3; zero key lease means infinite protection period. Sections named in Facts.

## Methods and limits

Architecture/configuration guide, no empirical host-compromise, delay or checkpoint-preservation evaluation.
