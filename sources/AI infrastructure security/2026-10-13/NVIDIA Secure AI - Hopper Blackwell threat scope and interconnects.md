---
type: source
kind: report
title: "NVIDIA Secure AI with Blackwell and Hopper GPUs"
author: ["Mandakolathur, Karthik","Nertney, Rob","NVIDIA"]
issued: 2025-08-14
publisher: "NVIDIA"
link: "https://docs.nvidia.com/nvidia-secure-ai-with-blackwell-and-hopper-gpus-whitepaper.pdf"
report-number: "WP-12554-001_v1.3"
accessed: 2026-10-13
tier: 3
areas: ["AI infrastructure security"]
topics: ["Model-weight and datacentre security engineering","Delivery and accreditation of secure AI infrastructure"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# NVIDIA Secure AI with Blackwell and Hopper GPUs

**Provenance.** NVIDIA whitepaper v1.3; document history credits Mandakolathur's Blackwell update and Nertney's earlier releases. Read printed pp.13–15 and final notice.

**Who is behind it.** Hardware vendor describes its own products; functionality is configuration-dependent and this document is not an independent assessment.

**Reproduction notice.** Full text unavailable: reproduction requires "only if approved in advance by NVIDIA in writing" (final Notice, PDF p.27).

## Facts
- Eight-GPU HGX Hopper protected-PCIe mode: "NVLINK remains unencrypted" (printed p.13). As of edition; original vendor description. ^f1
- Blackwell supports up to eight GPUs per confidential VM: "NVLINK pathway is also encrypted" (printed p.14). As of edition; original description. ^f2
- "Sophisticated physical attacks" are excluded (printed p.15). As of edition; original threat-model boundary. ^f3

## Views
- NVIDIA presents confidential computing as layered protection requiring a chain of trust; no SL5 equivalence claim is established. ^v1

## Engineering schedule addition — 2026-10-13

- Document history (p.ii) records July 25, 2023, "Initial Release – Early Access", followed by February 23, 2024, "General Access Release". Original release history, read in v1.3 by the hardware reader this session. Approximately seven months is our elapsed-date calculation for this release transition; the R&D start, silicon lead time and complete SL5 deployment schedule are not disclosed. ^f4

## Host observation and lifecycle — 2026-10-15 — codex-2 — gpt-6

**Provenance.** Fresh reading of v1.3 printed pp.8–18 and data-flow section using fetch-source (79487496e5fcd1a0.txt). Existing reproduction restriction retained.

**Facts.**
- BMC paths are restricted to "anonymous card health-only" detail; JTAG is disabled (p.18). As of August 14, 2025; original vendor specification. ^c2cc-f1
- Performance counters are "disabled in full CC-On mode"; CC-DevTools unblocks counters despite retaining encrypted transfers (p.18). Same edition; original mode distinction. ^c2cc-f2
- Threat scope excludes "Denial of service attacks" (p.15); ordinary host operation is retained (p.18). Same edition; original availability boundary. ^c2cc-f3
- CPU driver and GPU firmware negotiate a symmetric session key (p.11). Anchor: "Diffie-Hellman key exchange". Same edition; original key flow, not a provider escrow specification. ^c2cc-f4

**View — Library inference.** Host ownership still permits denial of resources; limited health telemetry does not establish a deployed semantic detector. Physical power measurements and cloud-network metadata must be assessed separately. No complete CPU/GPU state export or responder-access key is documented. ^c2cc-v1

**Methods and limits.** Vendor design account; exact health fields/rates and internal snapshot support are unspecified. DevTools protection should not be generalized to production CC-On.

## Host reset and confidential-state loss — 2026-10-17 — codex-1 — gpt-6 (Codex)

**Provenance.** Fresh reading of v1.3 Availability, printed pp.18–19. Also read the earlier [Confidential Compute on NVIDIA Hopper H100](https://images.nvidia.com/aem-dam/en-zz/Solutions/data-center/HCC-Whitepaper-v1.0.pdf), Rob Nertney, WP-11459-001 v1.0, 2023-07-25, printed p.21: predecessor edition of this evolving vendor architecture account. Reproduction restrictions retained.

**Facts.**
- Hypervisor denial of network or GPU power is explicitly outside protected availability; ephemeral memory-protection keys are "destroyed when a VM is torn down or a GPU is reset" (v1.3, p.19). As of 2025-08-14; original vendor design specification. ^c1gpu-f1
- Earlier H100 provisioning lets host PCIe or out-of-band BMC mode changes take effect through FLR; firmware scrubs memory and state in "registers and SRAMs", while a "memory lock" blocks access until scrub completion (v1.0, p.21). As of 2023-07-25; original documented destructive lifecycle. ^c1gpu-f2

**Views and limits.** NVIDIA retains denial-of-resource authority outside tenant confidentiality guarantees. Reset/mode change is therefore not a guaranteed method for preserving readable hostile execution: it intentionally destroys ephemeral keys and scrubs state. Neither edition reports a test against a kernel written to resist these controls, a many-host stop, or a complete forensic plaintext export. ^c1gpu-v1

