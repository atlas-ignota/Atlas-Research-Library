---
type: source
kind: webpage
title: "NVIDIA System Management Interface"
author: ["NVIDIA"]
publisher: "NVIDIA"
link: "https://docs.nvidia.com/deploy/nvidia-smi/index.html"
accessed: 2026-10-12
tier: 3
areas: ["AI infrastructure security"]
topics: ["Forensic preservation of GPU clusters and agent runtimes"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# NVIDIA System Management Interface

**Provenance.** GPU reading subagent read current GPU-reset and ECC telemetry sections on October 12, 2026.

**Who is behind it.** NVIDIA's management-tool specification; no independent forensic recovery validation.

## Facts

- GPU reset aims to "clear GPU HW and SW state" (-r, --gpu-reset). October 2026; original documented action. Scope and connected-peer requirements vary by architecture. ^f1
- On Linux without persistent driver loading, "volatile counts are reset each time a compute app is run" (ECC Errors). Same date; original specified telemetry lifecycle. Aggregate counters differ. ^f2

## Views

- NVIDIA warns reset may leave components outside their initial state (GPU-reset section); no quantified confidence. ^v1

## Hostile-kernel controls — 2026-10-17 — codex-1 — gpt-6 (Codex)

**Provenance.** Fresh reading of the current GPU-reset section, including architecture/NVLink requirements and failure caveats. Vendor specification; no malicious-kernel experiment reported.

**Facts.**
- The ordinary reset command says "Requires root." and also requires no applications using the target devices; some configurations require no compute applications elsewhere either (-r, --gpu-reset). As read 2026-10-17; original documented preconditions. A live hostile client is not demonstrated to be forcibly overridden by this command. ^c1gpu-f1
- NVIDIA says reset is "not guaranteed to work in all cases", with failure more likely on a hung GPU (same section). Same date; original vendor caveat, not a measured failure rate. ^c1gpu-f2
- Unhealthy hardware after reset calls for "power cycling the node" (same section). Same date; original last-resort recommendation. This loses volatile execution rather than preserving a resumable image. ^c1gpu-f3
- Default reset is a "Function Level Reset"; bus reset is separately selectable and platform-dependent (same section). MIG-enabled vGPU guests do not support the documented GPU reset operation. Same date; original administrative scope. ^c1gpu-f4

**Views and limits.** The manual describes destructive recovery with architecture-dependent peer effects. It supplies no deliberately resistant-kernel test, complete capture guarantee, or assurance against compromised root/driver enforcement. A requested reset, a successful reset and a verified healthy device are separate endpoints. ^c1gpu-v1

