---
type: "source"
kind: "dataset"
title: "Data on AI chip users"
author: ["Epoch AI"]
issued: "2026"
publisher: "Epoch AI"
link: "https://epoch.ai/data/ai-chip-users"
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

# Data on AI chip users

**Provenance.** Primary Epoch dataset, overview updated September 9, 2026, and its [companion methodology](https://epoch.ai/data/ai-chip-users-documentation/methodology), which states it was first published in September 2026. Read definitions, OpenAI modeling, and the installation-lag appendix; other developer case studies were skimmed. The archived text includes both public pages: Data on AI chip users - Deployment lags and generation modeling - Full text.

**Who is behind it.** Epoch models frontier-developer resources using company statements, industry analysts, media reports, chip-sales estimates and data-center research. Monte Carlo uncertainty includes judgmental input distributions. It does not have complete operator inventories; some premises come from leaks or unnamed industry reporting, explicitly distinguished in the model discussion. No funding specific to this dataset is stated on these pages.

## Facts

- The dataset’s definition of used is "operational availability" and "We do not model actual utilization rates" (Methodology, Notes 1). As of September 2026 edition, accessed October 17; original scope definition, **not actual executed FLOP/s**. ^f1
- Capacity is normalized to "1979 teraFLOP per second in FP8" for the H100 (Methodology, introductory definitions). As of September 2026; original normalization using peak dense eight-bit operations, with sixteen-bit fallback for older chips. This differs from the February 2025 NVIDIA-stock article’s FP16 normalization. ^f2
- OpenAI’s model assumes chip deployment lag "between 0.5 and 2 calendar quarters" (Methodology, OpenAI, Modeling). As of September 2026; original uncertain assumption, median around one quarter, affecting its modeled Hopper/Blackwell mix. It is not a measured global installation-lag distribution. ^f3
- The appendix states "Detailed empirical evidence of these deployment lags is lacking" (Methodology, Appendix: deployment lags between chip sales and data center deployments). As of September 2026; original evidence assessment. It distinguishes server assembly from installation after delivery and notes some delivered equipment is in transit or storage. ^f4
- A modeled output is "OpenAI Dec 31, 2025: 1.74M H100e (90% CI 1.25M–2.19M)" (Methodology, OpenAI, power model). As of the September 2026 model edition; original estimate of **available** capacity, not the number of physical H100s owned by OpenAI. ^f5

## Views

- Epoch argues that applying one typical lag can misestimate rapidly growing stocks when deployment times vary, and that industry-wide delays can temporarily separate sold from operational capacity (deployment-lag appendix). This is a methodological warning, without an empirically fitted global lag distribution. ^v1

## Summary

This dataset estimates capacity available to leading frontier developers rather than hardware ownership. It separates cloud allocations from the providers that own the devices, and distinguishes frontier-lab compute from other uses within firms such as Google and Meta. The methodology converts disclosed power or spending into chip counts and then H100-equivalents. Its estimates describe operational availability, explicitly allowing idle capacity rather than measuring utilization.

The OpenAI model is especially relevant to chip-generation turnover. Annual capacity additions are assigned a generation mix based on NVIDIA sales, shifted by an uncertain deployment lag. H100/H200 and Blackwell differ in power and throughput, so delay assumptions affect modeled generational capacity even at a fixed disclosed gigawatt total. The chosen lag spans half to two quarters; its existence and distribution are incompletely observed.

The deployment appendix clarifies that revenue recognition and customer receipt do not mean a chip is already delivering usable compute. Server assembly, transport, installation, power constraints and generation-specific technical delays can all intervene. It cites CoreWeave’s installation-time statements as one example, not a world-average measurement. It also warns that a single uniform lag can undercount rapidly added capacity when some fraction is deployed unusually quickly.

The source is a useful bridge from supply estimates to available-stock estimates, with transparent uncertainty. It does not supply a global generation-by-generation operational inventory or an observed permanent-retirement curve. Its peak eight-bit H100-equivalent units should be kept separate from physical-chip counts, actual inference performance and earlier FP16-normalized work.

## Key numbers

- OpenAI deployment-lag assumption: 0.5–2 quarters (Methodology, Modeling; f3).
- End-2025 OpenAI available capacity: 1.74 million H100e, 90% interval 1.25–2.19 million (power-model prose heading; f5).
- H100 normalization: 1,979 dense FP8 TFLOP/s (f2).

## Methods and limits

Monte Carlo models with disclosed proxy assumptions and judgmental uncertainty; no direct fleet census. Data-center power and revenue figures can have different scopes; user allocation and owner inventory must not be double-counted. Reading was targeted to definitions, the OpenAI model and deployment appendix, rather than a verification of every developer estimate.
