---
type: source
kind: webpage
title: "CUDA-GDB User Manual"
author: ["NVIDIA"]
issued: 2026-09-13
publisher: "NVIDIA"
link: "https://docs.nvidia.com/cuda/cuda-gdb/"
accessed: 2026-10-12
license: "Copyright © 2012-2026 NVIDIA Corporation & affiliates; reproduction only if approved in advance by NVIDIA in writing"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Forensic preservation of GPU clusters and agent runtimes"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# CUDA-GDB User Manual

**Provenance.** GPU reading subagent read release 13.4 §§3.3.1 and 4.5 on October 12, 2026; official debugger documentation. The page is "CUDA-GDB 13.4 documentation", "Last updated on Sep 13, 2026". No full text made: the manual's §17.1 Notice says "Reproduction of information in this document is permissible only if approved in advance by NVIDIA in writing, reproduced without alteration and in full compliance with all applicable export laws and regulations, and accompanied by all associated conditions, limitations, and notices." On 2026-10-12 the full-text pass re-fetched https://docs.nvidia.com/cuda/cuda-gdb/ (v13.4) and checked f1–f3 and v1 against it: all quotes match. One correction: the GPU core dump material is in §4.5 "GPU core dump support", not §6.5 (§6 is "Program Execution", with only §§6.1–6.2); f2, f3, v1 and this paragraph were corrected.

**Who is behind it.** GPU vendor engineering guidance; establishes documented behavior, not independent forensic integrity.

## Facts

- Breakpoints can "pause all the GPUs" on a system (§3.3.1), subject to CUDA_VISIBLE_DEVICES. October 2026 documentation; original behavior specification, not a cluster-wide freeze. ^f1
- GPU core dumps omit live "device instruction memory" (§4.5); disassembly uses original cubins. Same access date; original specification. ^f2
- An MPS client's dump faults "every other client" (§4.5). Same access date; original documented collateral effect. ^f3

## Views

- NVIDIA cautions that dump settings and enabling collection can affect behavior/performance (§4.5); numerical confidence unstated. ^v1

## Summary

GPU core dumps preserve configurable application state. They are not complete physical-VRAM or live-code images. Exception dumps require prior enablement; signals, automatic termination or concurrent developer tools can interrupt collection. Normal completion aborts the process unless skip_abort is selected. Debugger attachment therefore cannot be presumed neutral.

## Key numbers

- Release 13.4; no forensic completeness or latency percentage supplied.

## Methods and limits

Documented implementation behavior; shared/local/global/constant memory can be excluded. Confidential-compute collection requires devtools mode.

## Infinite-loop suspension — 2026-10-17 — codex-1 — gpt-6 (Codex)

**Provenance.** Fresh reading of §§3.3.4 and 6.1 in current manual, checking whether a non-completing kernel can be interrupted. Existing reproduction restriction retained.

**Facts.**
- For an application hanging or stuck in an infinite loop, CTRL+C causes "the GPUs are suspended" (§6.1). Inspection, modification, single stepping, resumption and termination are then available. As read 2026-10-17; original vendor documented behavior. ^c1gpu-f1
- The same section qualifies this as "limited to applications running within the debugger" (§6.1). §3.3.4 separately describes attaching to a process subject to root/ptrace permissions. Same date; retain both statements rather than assume unlimited attachment-and-stop coverage. ^c1gpu-f2

**Views and limits.** This is useful evidence of documented local suspension of non-completing work with inspectable state, not an adversarial evaluation. No intentionally resistant kernel, hostile driver/root, confidential production mode or many-host test is reported. Suspension in a debugger is not itself a complete durable export, and the earlier core-dump omissions still apply. ^c1gpu-v1

