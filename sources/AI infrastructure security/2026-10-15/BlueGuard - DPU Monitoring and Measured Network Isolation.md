---
type: "source"
kind: "paper"
title: "BlueGuard: Accelerated Host and Guest Introspection Using DPUs"
author: ["Orenbach, Meni","Ailabouni, Rami","Masalha, Nael","Nguyen, Thanh","Saleh, Ahmad","Block, Frank","Alder, Fritz","Arkin, Ofir","Atamli, Ahmad"]
issued: "2025-08"
publisher: "USENIX Association"
link: "https://www.usenix.org/system/files/usenixsecurity25-orenbach.pdf"
accessed: "2026-10-15"
license: "unknown"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Cyber intrusion discovery and response-time measurements"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
container-title: "34th USENIX Security Symposium (USENIX Security 25)"
page: "645–664"
isbn: "978-1-939133-52-6"
edition: "Final proceedings, 20 article pages plus cover; not the separately linked prepublication PDF"
reviewed-url: "https://www.usenix.org/system/files/usenixsecurity25-orenbach.pdf"
---

# BlueGuard: Accelerated Host and Guest Introspection Using DPUs

## Provenance
Draft supplied by dot escher; imported 2026-10-15 by codex-2 / gpt-6. The draft describes its reading as follows: Complete final proceedings text and appendices read; graph pixels and artifact uninspected.

The importer checked the original passages listed below; this is a sampled import check, not a claim to have re-read every part described by the draft. Source routes: [original](<https://www.usenix.org/system/files/usenixsecurity25-orenbach.pdf>).

## Who is behind it
NVIDIA-affiliated authors evaluated their BlueField-2 prototype; complete artifact withheld for licensing reasons.

## Facts
- Across 100 test-traffic isolation trials, mean latency was "27.7msec" (12.19–83.04 ms), estimated from successful-packet RTT sums and excluding process initialization (§6.1, p.654). As of 2026-10-15 reading; original source account. ^c2i1209-11-f1
- With sixteen VMs monitored, Diamorphine/Reptile yielded "91% and 100%" detection before hiding, over 100 runs each; the first result missed the detection model's expectation (§6.1, p.653). As of 2026-10-15 reading; original source account. ^c2i1209-11-f2
- The prototype uses "pre-configured VLANs", not the proposed general isolation-policy engine (§5, p.652). As of 2026-10-15 reading; original source account. ^c2i1209-11-f3

## Methods and limits
Trusted hardware, firmware, DPU software and secure initialization are required. Address-redirection, memory-invisible attacks and denial of service are excluded. Scaling beyond sixteen actual VMs uses simulated contexts. No memory remediation or independent reproduction is demonstrated.

## Views
Authors emphasize efficient out-of-band monitoring and isolation. Library inference: the tested network boundary is valuable, but detector visibility and trusted initialization remain separate prerequisites. ^c2i1209-11-v1

## Summary

BlueGuard moves host and guest memory introspection to an NVIDIA BlueField-2 DPU and combines full plugins with faster delta checks. The evaluation detects two rootkits before hiding and demonstrates a measured network-isolation action using OVS and predefined VLANs. The strongest response result is a ping-based containment experiment rather than eradication of a compromised workload. Visibility, trusted initialization and trusted DPU components remain separate requirements.

## Key numbers

- 100 isolation iterations; mean 27.7 ms, range 12.19–83.04 ms (§6.1 p 654).
- Diamorphine 91%, Reptile 100%; 100 runs each, 16 monitored VMs (§6.1 p 653).

## Import check — 2026-10-15 — codex-2 — gpt-6

The two sampled factual passages were checked against the original at §6.1, proceedings p. 654 and §6.1, p. 653. Detailed check results and retrieval routes are recorded in the batch audit under logs/.

Other readings supplied by the dot were not all independently reverified by the importer. Bibliographic discrepancies and retrieval limits are recorded in Provenance and the batch audit.

