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
title: "Improvements — NVIDIA DGX GB200 NVL72 2.0.0 Release Notes"
author: ["NVIDIA"]
publisher: "NVIDIA DGX documentation"
link: "https://docs.nvidia.com/dgx/dgxgb200nvl72-2-release-notes/improvements.html"
tier: 3
---

# Improvements — NVIDIA DGX GB200 NVL72 2.0.0 Release Notes

**Provenance.** Read release-note items62/73 on partition modes/multicast removal; last updated2026-10-07, no original release date inferred. Search found no existing note by title/link.

**Who is behind it.** Vendor release notes specifying behavior, without measured containment or correctness trials.

## Facts

- Default multi-tenancy partition mode1 requires "A GPU reset" when moving a GPU between partitions; Trusted mode2 permits P2P immediately "without a reset or service restart" (item62). As of 2026-10-07 update; original configuration behavior. ^f1
- GPUs with active multicast teams can be removed but become "Needs Reset" (item73). Same date; original behavior. ^f2

## Views

- Library inference: a partition move is neither universally nondestructive nor universally a stop. Its consequences depend on mode; reset requirements threaten volatile preservation, whereas immediate P2P capability does not imply quiescent execution. ^v1
