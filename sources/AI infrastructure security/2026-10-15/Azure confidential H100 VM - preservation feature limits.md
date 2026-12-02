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
title: "NCCads_H100_v5 sizes series"
author: ["Microsoft"]
issued: "2026-07-28"
publisher: "Microsoft Learn"
link: "https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/gpu-accelerated/nccadsh100v5-series"
tier: 3
---

# NCCads_H100_v5 sizes series

**Provenance.** Read official SKU hardware and Feature support table; dated2026-07-28 on page. Found through confidential-GPU migration searches.

**Who is behind it.** Microsoft specifies its own service; product documentation, not independent preservation testing.

## Facts

- The CPU/GPU TEE SKU has one94 GB H100NVL and 320 GiB host RAM (§hardware). As of 2026-07-28; original specification, naming "NVIDIA H100 NVL". ^f1
- Feature table lists "Live Migration" and "Memory Preserving Updates" as "Not Supported". Same date; original support specification. ^f2

## Views

- Library inference: ordinary Azure VM memory-preservation promises cannot be assumed for this confidential-GPU SKU. Lack of a supported feature does not prove no lower-level availability control exists. ^v1
