---
type: "source"
kind: "paper"
title: "GPU Lifetimes on Titan Supercomputer: Survival Analysis and Reliability"
author: ["Ostrouchov, George", "Maxwell, Don", "Ashraf, Rizwan A.", "Engelmann, Christian", "Shankar, Mallikarjun", "Rogers, James H."]
issued: "2020-11"
publisher: "SC20: International Conference for High Performance Computing, Networking, Storage and Analysis"
link: "http://dx.doi.org/10.1109/SC41405.2020.00045"
accessed: "2026-10-17"
tier: 1
areas: ["AI infrastructure security"]
topics: ["AI accelerator lifetimes, reuse and replacement"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: "verified"
retracted: false
doi: "10.1109/sc41405.2020.00045"
license: "https://ieeexplore.ieee.org/Xplorehelp/downloads/license-information/IEEE.html"
status: "unreviewed"
standing: "noncanonical"
---

# GPU Lifetimes on Titan Supercomputer: Survival Analysis and Reliability

**Provenance.** Primary SC20 study, found by following the lifetime assumptions in Epoch’s NVIDIA-stock analysis. Read the publicly posted [author PDF](https://christian-engelmann.de/publications/ostrouchov20gpu.pdf), especially §§I, III–VI and VII; inspected its censoring definitions and failure-interval sample. DOI metadata verified with the library bib helper. GPU Lifetimes on Titan Supercomputer - Survival Analysis and Reliability - Full text.

**Who is behind it.** ORNL researchers and operators analyze their own machine, supported by the U.S. Department of Energy’s Advanced Scientific Computing Research program. They release operational data and analysis code. Their direct access is strong evidence for this fleet, but it is a distinctive aging HPC system with a board-component defect, rather than a representative modern-AI GPU cohort.

## Facts

- Titan had "18,688 individual NVIDIA GPU accelerated compute nodes" and operated for "nearly 7 years" (§I, p. 1). As of its summer-2019 end of service; original operator/research record. These are fleet positions, not the number of distinct boards ever installed. ^f1
- The final rework involved "replacing 11,000 GPUs from late 2016 through much of 2017" (§I, p. 2). It addressed "a resistor on the GPU circuit board (not the GPU chip itself) due to silver sulﬁde corrosion" (same page). As of 2016–2017; original failure investigation. Throughout the paper GPU replacement means the entire board, and the rework includes preventive replacement. ^f2
- The interval histogram is explicitly "measured across GPUs which had at least one failure event" (§V, p. 6). Old-board DBE/OTB intervals "are clustered around 2.8 years" (same paragraph). As of the observed 2014–2019 analysis cohort; original conditional failure-interval analysis, **not an unconditional mean physical lifetime**. ^f3
- The survival analysis accounts for "proactive GPU replacement before failure" and the fact that "most units were still in operation when the system was shut down" (§VI, p. 8). As of study end; original censoring treatment. Inventory observation times are treated as exact failure times rather than interval-censored for simplicity. ^f4
- The authors explicitly say some units "continue in operation after OTB and DBE events (when a second reboot may be successful)" (§VI, p. 8). As of the observed cohort; original distinction between events and permanent removal. ^f5

## Views

- Ostrouchov and colleagues attribute strong spatial reliability differences to cooling and heat dissipation, and recommend considering those patterns in placement, scheduling and future-system design (§§VI–VII). The correlations and reliability model are specific to the observed system and defective board batch. ^v1

## Summary

This is a rare serial-number-based longitudinal accelerator reliability study. Titan’s operational inventory and event logs allow the authors to follow boards across locations, identify removals, and distinguish a new replacement batch from the original population. The main analysis excludes the earliest mechanical rework period and concentrates on the nearly six-year productive epoch beginning around 2014. The whole system operated for nearly seven years.

The unusual event is the replacement of roughly 11,000 of 18,688 positions—about 59%—during a rework triggered by board-resistor corrosion. Replacement includes preventive action. This is not evidence that 59% of modern GPU silicon normally wears out within the same period. The authors note other facilities using the same GPU architecture did not share the failure mode.

Their failure-interval histogram is often attractive as a simple lifetime number, but it conditions on devices with at least one observed DBE or off-bus event. Its old-batch concentration near 2.8 years must not be restated as a fleet-wide mean physical service life. The separate survival analysis uses censored observations for preventive replacements and boards still operating at shutdown; it also recognizes that some error events are recoverable by reboot.

The source therefore supplies mechanisms, detailed methods and public operational data for understanding physical attrition. It also illustrates why failure incidents, board replacement, system retirement and permanent disposal need separate treatment. The [ORNL retirement account](https://www.olcf.ornl.gov/2020/01/02/big-iron-afterlife-how-ornls-titan-supercomputer-was-recycled/) documents later recycling and spare-parts reuse, which the lifetime study itself does not fully characterize.

## Key numbers

- 18,688 positions; roughly seven system-service years (p. 1; f1).
- About 11,000 boards replaced, about 59% of positions (§VII, p. 11; f2).
- Old-batch failure-interval concentration near 2.8 years among boards with a recorded event (p. 6; f3). This is not mean unconditional lifetime.

## Methods and limits

Inventory reconciliation, event coalescing, Kaplan–Meier survival analysis and Cox regression. Proactive changes and surviving boards are censored; uncertain removal times are approximated by inventory dates. The distinctive corrosion batch and legacy K20X-era packaging limit generalization to newer AI fleets. Repeated events do not necessarily mean repeated physical failures or retirements.
