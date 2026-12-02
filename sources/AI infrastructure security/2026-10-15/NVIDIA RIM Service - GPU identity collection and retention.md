---
type: source
kind: webpage
title: "Introduction — RIM Service"
author: ["NVIDIA"]
publisher: "NVIDIA Attestation documentation"
link: "https://docs.nvidia.com/attestation/cloud-services/latest/rim/rim_introduction.html"
accessed: 2026-10-15
tier: 3
areas: ["AI infrastructure security"]
topics: ["Attestation evidence, appraisal and admission policies"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Introduction — RIM Service

**Provenance.** Original NVIDIA service description and privacy notice read in full; footer updated October 6, 2026, not a publication date.

**Who is behind it.** NVIDIA operates the attestation/reference-value service and states its own collection policy.

## Facts
- The privacy notice says NVIDIA collects "IP addresses", the "device’s unique identity" and "device certificates" for service provision, security, debugging and troubleshooting. As of 2026-10-15; original collection policy. ^f1
- Deletion occurs when data is "no longer needed" for those purposes; no fixed retention interval is specified (Privacy Notice). Same date; original policy. ^f2
- RIM reference structures originate in "Driver and VBIOS builds"; checked properties include hardware configuration, firmware, boot/runtime states, microcode and signed opaque data (Background). Same date; original architecture. ^f3

## Views
- Library inference: using external attestation infrastructure can expose device identity and connection metadata without disclosing the application model or inputs. This service description is not evidence that every confidential-GPU workload contacts NRAS. ^v1
