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
title: "NVIDIA MLNX-OS User Manual v3.12.5000"
author: ["NVIDIA"]
issued: "2025-05"
publisher: "NVIDIA Networking"
link: "https://docs.nvidia.com/networking/display/nvidia-mlnx-os-user-manual-v3-12-5000.5000.pdf"
tier: 3
---

# NVIDIA MLNX-OS User Manual v3.12.5000

**Provenance.** Read InfiniBand Interface Commands §§10.4.5.1,10.4.5.5 and 10.4.5.12 in official PDF; edition date from document history.

**Who is behind it.** Switch vendor's command specification; no independent isolation experiment.

## Facts

- Interface shutdown "Disables the interface. The no form of the command enables the interface." (§10.4.5.5, p.375). As of May 2025 edition; original semantics. ^f1
- Interface ranges are supported on "1U" systems (§10.4.5.1, p.374); internal-link state changes can generate SNMP notifications (§10.4.5.12, p.378). Same date; original command support. ^f2

## Views

- Library inference: switch-side port disable can remove a host's path without its OS cooperation if management remains trusted. It does not suspend CPU/GPU computation or create a coherent checkpoint; peer timeouts and application error handling can change state. ^v1
