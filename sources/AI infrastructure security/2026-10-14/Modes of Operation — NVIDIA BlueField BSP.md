---
type: "source"
kind: "webpage"
title: "Modes of Operation — NVIDIA BlueField BSP"
author: ["NVIDIA"]
publisher: "NVIDIA"
link: "https://networking-docs.nvidia.com/bsp/latest/modes-of-operation"
accessed: "2026-10-14"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Hardware control authority and firmware recovery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Modes of Operation — NVIDIA BlueField BSP

## Provenance

Imported from `dot escher 2026-10-14/NVIDIA BlueField Modes of Operation - Host Isolation Requires Restricted Mode.md`. Two quoted fact blocks were checked against [Undated mutable latest BlueField BSP documentation, accessed 2026-10-14](https://networking-docs.nvidia.com/bsp/latest/modes-of-operation). The importer read the cited passages.

## Who is behind it

NVIDIA describes its own product's intended configuration. Strong authority for supported modes, with vendor incentives; no independent adversarial test is provided.

## Facts

- The Introduction table labels default DPU mode "Host-trusted"; restricted Zero Trust mode is a separate configuration. Original vendor documentation, accessed 2026-10-14. ^f1

- In Zero Trust mode, "firmware flashing from the host is restricted" (DPU Mode in Zero Trust). The document assigns full control to the data-center administrator through Arm or BMC; individual restrictions are configurable. Original documentation, accessed 2026-10-14. ^f2

## Views

NVIDIA recommends restricted mode for strict host isolation, reasoning from the blocked management operations. This is a vendor boundary claim, without measured resistance to DPU-administrator compromise or a quantified assurance level. ^v1
