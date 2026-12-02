---
type: "source"
kind: "dataset"
title: "Data on AI chip sales"
author: ["Epoch AI"]
issued: "2026"
publisher: "Epoch AI"
link: "https://epoch.ai/data/ai-chip-sales"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI accelerator lifetimes, reuse and replacement"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: "page"
retracted: false
license: "Creative Commons Attribution"
status: "unreviewed"
standing: "noncanonical"
---

# Data on AI chip sales

**Provenance.** Primary Epoch dataset and its [methodology](https://epoch.ai/data/ai-chip-sales-documentation/methodology), read from the fetched original pages. Read scope and NVIDIA reconstruction in detail and skimmed other designers’ methods. The later [January 2026 analysis](https://epoch.ai/data-insights/ai-chip-production) uses this dataset; it is a related analysis, not an independent inventory. Data on AI chip sales - Generation counts and normalization - Full text.

**Who is behind it.** Epoch researchers reconstruct supply from financial documents, earnings commentary, analysts and reported prices. Exact volumes are often undisclosed. The public model incorporates professional estimates that are not direct operator observations, and some source reporting is commercially interested. Funding for this dataset is not identified in the reviewed pages.

## Facts

- Scope is "total sales or shipments of the flagship AI chips" from Amazon, AMD, Cambricon, Huawei, NVIDIA and Google (Methodology, Summary). As accessed October 17, 2026; original dataset definition, **not installed or in-use stock**. ^f1
- The NVIDIA model compares its reconstruction with a company statement that it "has shipped 4M Hopper GPUs and 3M Blackwell GPUs through October 2025" (Methodology, NVIDIA). As of the source’s late-2025 reference point; repeats NVIDIA’s disclosure, not independently audited chips. NVIDIA’s original event statement was not separately inspected in this pass. ^f2
- The model groups "H200s with H100s and B100s with B200s" because sales breakouts are absent (Methodology, NVIDIA’s revenue mix). As accessed October 17, 2026; original modeling decision. These rows cannot establish individual H100 versus H200 installed counts. ^f3
- The methodology says "we round down the sale of data center GPUs that don’t appear in this list to zero", notably the L40 (same section). As accessed October 17, 2026; original coverage simplification. This excludes part of the broader stock relevant to small or non-frontier workloads. ^f4

## Views

- Epoch judges that restricting NVIDIA estimates to 2022 onward captures most existing capacity, citing fast growth and an assumed typical life of three to six years (NVIDIA, Revenue-based model). The life range is a modeling premise, not a measured retirement result. ^v1

## Summary

The dataset supplies chip-generation quantities and performance equivalents suitable for a supply history. For NVIDIA and AMD, revenue is allocated among products and divided by estimated selling prices. Google TPU volume is inferred using Broadcom earnings and estimated chip production costs and margins. Amazon relies more heavily on direct volume statements and data-center evidence; other designers have different evidentiary bases. Consequently estimates across vendors do not all represent the same observation process.

NVIDIA presents a particularly important identification problem. Revenue includes GPU cards, server components and small software/cloud amounts; prices vary across bulk contracts and form factors. The model tries to allow for these differences and checks inferred totals against NVIDIA’s aggregate Hopper and Blackwell shipment statements. Several generations or variants remain grouped. The distinction between a physical chip, a two-chip module, a server and an H100-equivalent must be maintained when using the data.

The accessible quarterly table in the companion analysis reports units and H100-equivalent output with uncertainty bounds and flags for incomplete periods. These are shipment or sale estimates, not an operational inventory. Applying them to the proportion of compute running a new hardware safeguard requires additional assumptions about deployment lags, retirement, resale/redeployment, performance normalization and whether the mechanism reaches all chip designs. The dataset does not itself measure those transitions.

## Key numbers

- Vendor disclosure repeated by Epoch: four million Hopper and three million Blackwell GPUs shipped through October 2025 (Methodology; f2). These are shipments, not confirmed live capacity.
- Recent NVIDIA histories begin in 2022; older-device omission is justified by an assumed three-to-six-year typical lifetime and growth, not a census (NVIDIA model; v1).

## Methods and limits

Revenue-to-unit inference, uncertain prices, groupings and different vendor evidence. Much of the apparently precise table is modeled. No installation dates, physical serial-number tracking, survival estimates or utilization observations are supplied. A separate Epoch stock study models some of those features differently.
