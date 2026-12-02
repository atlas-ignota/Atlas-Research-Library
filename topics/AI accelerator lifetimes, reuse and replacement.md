---
type: topic
title: "AI accelerator lifetimes, reuse and replacement"
areas: ["AI infrastructure security"]
updated: 2026-10-17
written-by: "gpt-6"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# AI accelerator lifetimes, reuse and replacement

**Scope.** Accounting estimates, physical replacement/destruction, used-GPU sales, service commitments and generation models; [[Compute thresholds and hardware verification]] covers control design and [[AI investment, financing and supply chain]] covers financing.

**Read this first.** This note organizes the linked library readings; it does not repeat their primary-source checks. Measurements, proposals, provider claims and legal instruments retain the dates and limits stated in those readings.

## Overview

- **Depreciation.** Alphabet increased server accounting life from four to six years beginning in 2023. This depreciation estimate does not establish physical operating duration, resale timing or the replacement schedule for chips lacking proposed safeguards. [Alphabet Form 10-K 2023 - Six-year server and network estimates f1](../sources/AI%20infrastructure%20security/2026-10-17/Alphabet%20Form%2010-K%202023%20-%20Six-year%20server%20and%20network%20estimates.md).
- **Replacement counts.** Blue Waters operators report 123 GPU replacements among over 4,200 parts during roughly eight production years. This cumulative K20X-installation count is distinct from annual failure probability or worldwide retirement share. [Blue Waters system and component reliability f2](../sources/AI%20infrastructure%20security/2026-10-17/Blue%20Waters%20system%20and%20component%20reliability.md).
- **Documented disposal.** ORNL reports shredding Titan circuit boards, CPUs and GPUs after decommissioning; the contractor identifies memory as the only reused component. This bounds assumptions that retired accelerator capacity necessarily survives resale. [Big Iron Afterlife - How ORNL Titan Supercomputer Was Recycled f2](../sources/AI%20infrastructure%20security/2026-10-17/Big%20Iron%20Afterlife%20-%20How%20ORNL%20Titan%20Supercomputer%20Was%20Recycled.md).
- **Availability models.** Epoch defines chip use as operational availability without modelling utilization. Its September 2026 dataset estimates available compute, rather than executed FLOP, workload activity or comprehensive safeguard coverage. [Data on AI chip users - Deployment lags and generation modeling f1](../sources/AI%20infrastructure%20security/2026-10-17/Data%20on%20AI%20chip%20users%20-%20Deployment%20lags%20and%20generation%20modeling.md).

## Facts

### Accounting estimates and selected early retirements

- Alphabet increased server accounting life from four to six years beginning in 2023. This depreciation estimate does not establish physical operating duration, resale timing or the replacement schedule for chips lacking proposed safeguards. [Alphabet Form 10-K 2023 - Six-year server and network estimates f1](../sources/AI%20infrastructure%20security/2026-10-17/Alphabet%20Form%2010-K%202023%20-%20Six-year%20server%20and%20network%20estimates.md).
- Amazon extended server accounting life from four to five years effective January 2022, with a separate networking change. These depreciation estimates do not establish actual retirement ages or governed-hardware replacement speed. [Amazon Form 10-K 2022 - Server and networking life extensions f1](../sources/AI%20infrastructure%20security/2026-10-17/Amazon%20Form%2010-K%202022%20-%20Server%20and%20networking%20life%20extensions.md).
- Amazon reports roughly $920 million in accelerated depreciation and related charges following selected early retirements in 2024. No device counts or retirement ages are given, limiting legacy-capacity removal estimates. [Amazon Form 10-K 2024 - Life extension reversal and early retiremen f3](../sources/AI%20infrastructure%20security/2026-10-17/Amazon%20Form%2010-K%202024%20-%20Life%20extension%20reversal%20and%20early%20retirements.md).
- Amazon shortened accounting life from six to five years for a subset of server and networking equipment in January 2025. The subset qualification prevents treating this as its entire fleet's retirement schedule. [Amazon Form 10-K 2025 - Shorter lives for a subset of equipment f1](../sources/AI%20infrastructure%20security/2026-10-17/Amazon%20Form%2010-K%202025%20-%20Shorter%20lives%20for%20a%20subset%20of%20equipment.md).
- CoreWeave extended computing-equipment accounting life from five to six years effective January 2023. The estimate does not establish six-year physical GPU survival, replacement timing or remaining equivalent performance. [CoreWeave Form 10-K 2025 - Six-year computing equipment estimate f1](../sources/AI%20infrastructure%20security/2026-10-17/CoreWeave%20Form%2010-K%202025%20-%20Six-year%20computing%20equipment%20estimate.md).

- Meta's fiscal-2022 filing records successive useful-life extensions to four-and-a-half and five years in different quarters, attributed to expected longer refresh cycles; these accounting estimates do not identify actual fleet retirement ages or physical GPU survival. [Meta Platforms 2023 f1, f2, v1](../sources/AI%20infrastructure%20security/2026-10-17/Meta%20Form%2010-K%202022%20-%20Two%20server%20useful-life%20extensions.md).
- Meta's fiscal-2025 filing increases estimated lives for most servers and network assets to five-and-a-half years from January 2025, while reporting a five-to-five-and-a-half-year table range; the coverage and depreciation change are management estimates rather than measured physical-life extension. [Meta Platforms 2026 f1, f2, f3, v1](../sources/AI%20infrastructure%20security/2026-10-17/Meta%20Form%2010-K%202025%20-%20Five-to-five-and-a-half-year%20server%20lives.md).
- Microsoft's fiscal-2023 filing extends server and network-equipment useful lives from four to six years following a July 2022 assessment, effective in fiscal 2023; the reported earnings effect and efficiency rationale concern prospective depreciation estimates rather than observed equipment retirement dates. [Microsoft Corporation 2023 f1, f2, f3, v1](../sources/AI%20infrastructure%20security/2026-10-17/Microsoft%20Form%2010-K%202023%20-%20Server%20and%20network%20useful%20lives.md).
- Microsoft's fiscal-2026 filing gives servers and network equipment a two-to-six-year accounting useful-life range and depreciates over the shorter estimated life or lease term; it does not assign GPU models to endpoints or present the range as a physical retirement rule. [Microsoft Corporation 2026 f1, f2, v1](../sources/AI%20infrastructure%20security/2026-10-17/Microsoft%20Form%2010-K%202026%20-%20Current%20server%20useful-life%20range.md).

### Physical replacement and disposal

- ORNL reports shredding Titan circuit boards, CPUs and GPUs after decommissioning; the contractor identifies memory as the only reused component. This bounds assumptions that retired accelerator capacity necessarily survives resale. [Big Iron Afterlife - How ORNL Titan Supercomputer Was Recycled f2](../sources/AI%20infrastructure%20security/2026-10-17/Big%20Iron%20Afterlife%20-%20How%20ORNL%20Titan%20Supercomputer%20Was%20Recycled.md).
- Blue Waters operators report 123 GPU replacements among over 4,200 parts during roughly eight production years. This cumulative K20X-installation count is distinct from annual failure probability or worldwide retirement share. [Blue Waters system and component reliability f2](../sources/AI%20infrastructure%20security/2026-10-17/Blue%20Waters%20system%20and%20component%20reliability.md).

- Ostrouchov and colleagues distinguish Titan's defective-board replacement campaign from unconditional GPU lifetime: failure intervals were conditional on observed events, many boards were censored or proactively replaced, and some continued operating after errors. [Ostrouchov 2020 f2, f3, f4, f5](../sources/AI%20infrastructure%20security/2026-10-17/GPU%20Lifetimes%20on%20Titan%20Supercomputer%20-%20Survival%20Analysis%20and%20Reliability.md).
- Cui and colleagues observe GPU replacements in a configured A100/GH200-H100 fleet with unequal observation windows and moderate utilization; the reported replacement counts establish neither a fleet lifetime distribution nor the eventual disposal or resale of removed devices. [Cui 2025 f1, f2, f3, f4, f5](../sources/AI%20infrastructure%20security/2026-10-17/Story%20of%20Two%20GPUs%20-%20Resilience%20of%20Hopper%20H100%20and%20Ampere%20A100.md).

### Resale and service commitments

- CCIR collects executed used-GPU prices from eBay sold listings, separating them from asks and modelled valuations. The resale observations do not count operational deployments or identify how many accelerators remain in use. [CCIR The Secondary Market - Executed used GPU prices f1](../sources/AI%20infrastructure%20security/2026-10-17/CCIR%20The%20Secondary%20Market%20-%20Executed%20used%20GPU%20prices.md).
- CoreWeave's CFO reports an A100 service contract extending into 2029. The management statement concerns a capacity commitment, rather than inspected contract terms, completed future service or individual-chip age. [CoreWeave Q2 2026 earnings call - A100 capacity contracted into 202 f1](../sources/AI%20infrastructure%20security/2026-10-17/CoreWeave%20Q2%202026%20earnings%20call%20-%20A100%20capacity%20contracted%20into%202029.md).

- Hydra reports GPU dispositions spanning assets under a month to nearly five years old; these seller-reported transfers demonstrate secondary-market activity, while unpublished individual dates and cohort details limit claims about physical lifetime or general residual values. [Golden 2026 f1, f2, f3](../sources/AI%20infrastructure%20security/2026-10-17/GPU%20Residuals%20-%20A%20Continued%20Higher%20for%20Longer%20Regime.md).

### Supply, availability and turnover models

- Romeo Dean's Compute Forecast defines AI-relevant hardware by performance thresholds and H100 TPP. Excluded weaker legacy/consumer hardware prevents interpreting the denominator as every usable computer. [Compute Forecast - AI 2027 f1](../sources/AI%20infrastructure%20security/2026-10-17/Compute%20Forecast%20-%20AI%202027.md).
- Heim calls the generation-share projection's values approximations. Combining performance gains and extrapolated NVIDIA revenue yields an illustration, rather than an audited all-vendor inventory or measured hardware-safeguard uptake. [Considerations and Limitations for AI Hardware-Enabled Mechanisms f2](../sources/AI%20infrastructure%20security/2026-10-17/Considerations%20and%20Limitations%20for%20AI%20Hardware-Enabled%20Mechanisms.md).
- Epoch estimates flagship sales/shipments across six designers. Its generation-resolved supply series differs from installed/in-use stock and cannot independently establish current capacity or retirement. [Data on AI chip sales - Generation counts and normalization f1](../sources/AI%20infrastructure%20security/2026-10-17/Data%20on%20AI%20chip%20sales%20-%20Generation%20counts%20and%20normalization.md).
- Epoch defines chip use as operational availability without modelling utilization. Its September 2026 dataset estimates available compute, rather than executed FLOP, workload activity or comprehensive safeguard coverage. [Data on AI chip users - Deployment lags and generation modeling f1](../sources/AI%20infrastructure%20security/2026-10-17/Data%20on%20AI%20chip%20users%20-%20Deployment%20lags%20and%20generation%20modeling.md).

- Emberson, Snodin and Owen estimate leading chip designs' frontier-use duration from release to last known model publication, using an inactivity filter; the result measures selected design-level use, rather than board wear, purchase-to-retirement age or disappearance from secondary workloads. [Emberson 2025 f1, f2, f3, f4](../sources/AI%20infrastructure%20security/2026-10-17/Leading%20AI%20chip%20designs%20are%20used%20for%20around%20four%20years%20in%20frontier%20training.md).
- Emberson and Owen estimate rapidly growing installed NVIDIA compute using assumed service-life and resale distributions; sensitivity to lifetime assumptions reflects recent purchases dominating stock and does not measure retirement ages or show old chips become unusable. [Emberson 2025 f1, f2, f3, f5, v1](../sources/AI%20infrastructure%20security/2026-10-17/The%20stock%20of%20computing%20power%20from%20NVIDIA%20chips%20is%20doubling%20every%2010%20months.md).

## Views

### Supply, availability and turnover models

- Ånestrand calculates 1.384 years to reproduce initial capacity at a 1.65 annual multiplier, then allows three to five years for logistics and slowdown. This conditional model is distinct from measured replacement or safeguard uptake. [Can Hardware Save Us from Software f1](../sources/AI%20infrastructure%20security/2026-10-17/Can%20Hardware%20Save%20Us%20from%20Software.md).

## Contradictions

## Key numbers

- Alphabet: server accounting life increased from four to six years in 2023; this is a depreciation estimate. [Alphabet Form 10-K 2023 - Six-year server and network e f1](../sources/AI%20infrastructure%20security/2026-10-17/Alphabet%20Form%2010-K%202023%20-%20Six-year%20server%20and%20network%20estimates.md).
- Blue Waters: 123 GPU replacements across roughly eight production years, rather than an annual failure rate. [Blue Waters system and component reliability f2](../sources/AI%20infrastructure%20security/2026-10-17/Blue%20Waters%20system%20and%20component%20reliability.md).

## Open questions

None linked.

## Gaps

Titan supplies system-specific operating-survival analysis, and selected installations supply replacement histories. Representative whole-fleet retirement distributions, resale volumes and all-compute safeguard-adoption dates remain unmeasured by these sources.

## Sources

- [Alphabet Inc. — Form 10-K for fiscal 2023](../sources/AI%20infrastructure%20security/2026-10-17/Alphabet%20Form%2010-K%202023%20-%20Six-year%20server%20and%20network%20estimates.md) · tier 1 · report · 2024
- [Amazon.com, Inc. — Form 10-K for fiscal 2024](../sources/AI%20infrastructure%20security/2026-10-17/Amazon%20Form%2010-K%202024%20-%20Life%20extension%20reversal%20and%20early%20retirements.md) · tier 1 · report · 2025
- [Blue Waters system and component reliability](../sources/AI%20infrastructure%20security/2026-10-17/Blue%20Waters%20system%20and%20component%20reliability.md) · tier 1 · paper · 2023
- [CoreWeave, Inc. — Form 10-K for fiscal 2025](../sources/AI%20infrastructure%20security/2026-10-17/CoreWeave%20Form%2010-K%202025%20-%20Six-year%20computing%20equipment%20estimate.md) · tier 1 · report · 2026
- [GPU Lifetimes on Titan Supercomputer: Survival Analysis and Reliability](../sources/AI%20infrastructure%20security/2026-10-17/GPU%20Lifetimes%20on%20Titan%20Supercomputer%20-%20Survival%20Analysis%20and%20Reliability.md) · tier 1 · paper · 2020
- [Leading AI chip designs are used for around four years in frontier training](../sources/AI%20infrastructure%20security/2026-10-17/Leading%20AI%20chip%20designs%20are%20used%20for%20around%20four%20years%20in%20frontier%20training.md) · tier 1 · post · 2025
- [Meta Platforms, Inc. — Form 10-K for fiscal 2025](../sources/AI%20infrastructure%20security/2026-10-17/Meta%20Form%2010-K%202025%20-%20Five-to-five-and-a-half-year%20server%20lives.md) · tier 1 · report · 2026
- [Microsoft Corporation — Form 10-K for fiscal 2023](../sources/AI%20infrastructure%20security/2026-10-17/Microsoft%20Form%2010-K%202023%20-%20Server%20and%20network%20useful%20lives.md) · tier 1 · report · 2023
- [The stock of computing power from NVIDIA chips is doubling every 10 months](../sources/AI%20infrastructure%20security/2026-10-17/The%20stock%20of%20computing%20power%20from%20NVIDIA%20chips%20is%20doubling%20every%2010%20months.md) · tier 1 · post · 2025
- [Amazon.com, Inc. — Form 10-K for fiscal 2022](../sources/AI%20infrastructure%20security/2026-10-17/Amazon%20Form%2010-K%202022%20-%20Server%20and%20networking%20life%20extensions.md) · tier 2 · report · 2023
- [Amazon.com, Inc. — Form 10-K for fiscal 2025](../sources/AI%20infrastructure%20security/2026-10-17/Amazon%20Form%2010-K%202025%20-%20Shorter%20lives%20for%20a%20subset%20of%20equipment.md) · tier 2 · report · 2026
- [Big Iron Afterlife: How ORNL’s Titan Supercomputer Was Recycled](../sources/AI%20infrastructure%20security/2026-10-17/Big%20Iron%20Afterlife%20-%20How%20ORNL%20Titan%20Supercomputer%20Was%20Recycled.md) · tier 2 · article · 2020
- [Can Hardware Save Us from Software?](../sources/AI%20infrastructure%20security/2026-10-17/Can%20Hardware%20Save%20Us%20from%20Software.md) · tier 2 · post · 2026
- [Compute Forecast](../sources/AI%20infrastructure%20security/2026-10-17/Compute%20Forecast%20-%20AI%202027.md) · tier 2 · report · 2025
- [Considerations and Limitations for AI Hardware-Enabled Mechanisms](../sources/AI%20infrastructure%20security/2026-10-17/Considerations%20and%20Limitations%20for%20AI%20Hardware-Enabled%20Mechanisms.md) · tier 2 · post · 2024
- [CoreWeave, Inc. — Q2 2026 Earnings Call (corrected transcript)](../sources/AI%20infrastructure%20security/2026-10-17/CoreWeave%20Q2%202026%20earnings%20call%20-%20A100%20capacity%20contracted%20into%202029.md) · tier 2 · report · 2026
- [Data on AI chip sales](../sources/AI%20infrastructure%20security/2026-10-17/Data%20on%20AI%20chip%20sales%20-%20Generation%20counts%20and%20normalization.md) · tier 2 · dataset · 2026
- [Data on AI chip users](../sources/AI%20infrastructure%20security/2026-10-17/Data%20on%20AI%20chip%20users%20-%20Deployment%20lags%20and%20generation%20modeling.md) · tier 2 · dataset · 2026
- [GPU Residuals: A Continued Higher for Longer Regime](../sources/AI%20infrastructure%20security/2026-10-17/GPU%20Residuals%20-%20A%20Continued%20Higher%20for%20Longer%20Regime.md) · tier 2 · post · 2026
- [Meta Platforms, Inc. — Form 10-K for fiscal 2022](../sources/AI%20infrastructure%20security/2026-10-17/Meta%20Form%2010-K%202022%20-%20Two%20server%20useful-life%20extensions.md) · tier 2 · report · 2023
- [Microsoft Corporation — Form 10-K for fiscal 2026](../sources/AI%20infrastructure%20security/2026-10-17/Microsoft%20Form%2010-K%202026%20-%20Current%20server%20useful-life%20range.md) · tier 2 · report · 2026
- [Story of Two GPUs: Characterizing the Resilience of Hopper H100 and Ampere A100 GPUs](../sources/AI%20infrastructure%20security/2026-10-17/Story%20of%20Two%20GPUs%20-%20Resilience%20of%20Hopper%20H100%20and%20Ampere%20A100.md) · tier 2 · paper · 2025
- [The Secondary Market](../sources/AI%20infrastructure%20security/2026-10-17/CCIR%20The%20Secondary%20Market%20-%20Executed%20used%20GPU%20prices.md) · tier 2 · webpage · undated
