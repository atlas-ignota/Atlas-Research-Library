---
type: source
kind: report
title: "NVIDIA Trusted Computing Solutions R595 GA Release Notes"
author: ["NVIDIA"]
issued: 2026
publisher: "NVIDIA"
link: "https://docs.nvidia.com/595trd1-trusted-computing-solutions-release-notes.pdf"
report-number: "RN-12817-001_v02; April 2026"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Hardware control authority and firmware recovery"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# NVIDIA Trusted Computing Solutions R595 GA Release Notes

## Provenance
Read Overview, feature matrix, Known Issues and Notice in the April 2026 v02 PDF. Found through current confidential-computing deployment searches.

## Who is behind it
Vendor release documentation, useful for supported combinations and acknowledged limits; no independent attack test.

## Reproduction notice

## Facts
- Protected PCIe lacks key rotation: "not supported with PPCIe"; replacement keys require terminating and relaunching CVMs (Known Issues, p.9). Original vendor limitation, April 2026. ^f1
- Admission can be enabled manually through a "GPU-Ready bit" (Known Issues, p.10). Full CC-on rejects workloads until SDK or user enables it; devtools starts ready and fails attestation. Same edition; original behavior. ^f2
- PPCIe IV exhaustion causes transfers to "fail to complete" (Known Issues, p.9). Same edition; original known issue. ^f3

## Views
NVIDIA recommends regular attestation and periodic key renewal through supported mechanisms/restarts. No quantified assurance level. ^v1

## Summary
Operational mode, firmware and driver versions matter. Manual readiness must not be mistaken for independent verification or safe key release. The key-rotation warning describes exposure accumulation, not a demonstrated AES break.

## Key numbers
- CUDA 13.2 and driver595.58.03 (Overview p.4); 96-bit deterministic transfer IV (Known Issues p.9, f3).

## Methods and limits
Vendor support matrix and acknowledged bugs. No shutdown latency, attack success rate or adversarial validation.
