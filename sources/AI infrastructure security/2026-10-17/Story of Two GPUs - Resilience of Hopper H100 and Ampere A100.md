---
type: "source"
kind: "paper"
title: "Story of Two GPUs: Characterizing the Resilience of Hopper H100 and Ampere A100 GPUs"
author: ["Cui, Shengkun", "Patke, Archit", "Nguyen, Hung", "Ranjan, Aditya", "Chen, Ziheng", "Cao, Phuong", "Bauer, Gregory", "Bode, Brett", "Di Martino, Catello", "Jha, Saurabh", "Narayanaswami, Chandra", "Sow, Daby", "Kalbarczyk, Zbigniew T.", "Iyer, Ravishankar K."]
issued: "2025-11-15"
publisher: "Proceedings of the International Conference for High Performance Computing, Networking, Storage and Analysis"
link: "http://dx.doi.org/10.1145/3712285.3759821"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI accelerator lifetimes, reuse and replacement"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: "verified"
retracted: false
doi: "10.1145/3712285.3759821"
license: "http://www.acm.org/publications/policies/copyright_policy#Background"
arxiv: "2503.11901"
status: "unreviewed"
standing: "noncanonical"
---

# Story of Two GPUs: Characterizing the Resilience of Hopper H100 and Ampere A100 GPUs

**Provenance.** Primary Delta study; read arXiv v4 dated December 10, 2025, especially §§2–5 and the replacement paragraph in §4.1. The earlier title was *Characterizing GPU Resilience and Impact on AI/HPC Systems*; both titles refer to arXiv 2503.11901 and belong in this note. DOI and arXiv were separately verified by bib. Issued/publisher below use the DOI record (November 15, 2025); arXiv first submission is March 14, 2025. No full text was published in the library: p. 1 says "It is posted here for your personal use. Not for redistribution."

**Who is behind it.** University of Illinois/NCSA researchers and operators with IBM Research and Nokia Bell Labs collaborators analyze system logs and job outcomes from Delta. Their direct operational access is valuable, but this is one maintained public HPC installation. Public-research and IBM support is acknowledged; the study is not an independent audit of global GPU attrition.

## Facts

- The configuration is "448 A100 GPUs" and "608 H100 96 GB GPUs", totaling 1,056 (§2.1, p. 3). As of the observed Delta configuration; original denominators, with H100s integrated into GH200 Superchips, not the discrete-card population. ^f1
- Observation covers "895 days from October 2022 to March 2025 for A100 GPUs" and "146 days from October 2024 to March 2025 for H100 GPUs", totaling "11.7 million GPU hours" (§3.1, p. 4). Original exposure windows; H100 has much shorter follow-up. ^f2
- "four A100 GPUs were replaced due to GPU’s failure to boot-up" during the 895-day window (§4.1, GPU Failure and Replacement, p. 7). As of March 2025; original replacement count among 448 configured A100s. Subsequent repair, resale or disposal of removed units is not reported. ^f3
- "two GPUs were replaced due to uncorrectable memory errors and row remapping failures" during the 146-day H100 window (same paragraph, p. 7). As of March 2025; original replacement count among 608 configured GH200-integrated H100s. ^f4
- Mean GPU utilization was "51%" for A100 and "41%" for H100 (§2.2, p. 3). During the respective operational periods; original workload context, rather than a guarantee about continuously saturated AI fleets. ^f5

## Views

- Cui and colleagues argue that H100 memory resilience is a weak link, despite improved resilience in other H100 hardware components. They recommend stronger error handling and evaluate capacity overprovisioning to manage temporary unavailability (§§4–6). Error rates, availability and replacement rates answer different questions. ^v1

## Summary

The latest version directly compares maintained A100 and GH200-integrated H100 systems using GPU logs, scheduler records and job outcomes. The observation windows differ substantially: 895 days for the A100 fleet and 146 for H100. The configured denominators are 448 and 608 GPUs, and total exposure is 11.7 million GPU-hours. Utilization averages 51% and 41%, respectively.

For physical attrition the most relevant passage appears well beyond the abstract: four A100s were replaced because they would not boot, and two H100s because uncorrectable memory errors or row-remapping failures required replacement. These are device replacement counts over stated windows. They should not be mixed with the much larger numbers of critical logged errors or failed jobs elsewhere in the paper. Recovery frequently involves draining nodes and resetting GPUs; a temporary fault can therefore affect useful capacity without removing a device permanently.

The denominators allow within-fleet comparisons but do not establish a mature lifetime distribution. The H100 window is short and the integration differs from discrete H100 installations. Temperature, workload and operator response affect outcomes; early operational replacements and later wear-out cannot be inferred from the same short exposure. Removed devices’ subsequent repair or reuse is not documented.

The paper is valuable as modern-generation operational evidence and as a guide to separating chip replacement from job interruption. Its latest revision changes the title and findings from the version still visible in some search results. The explicit redistribution notice prevents a library full text, even though the author PDF is publicly accessible on arXiv.

## Key numbers

- A100: four replacements / 448 configured GPUs over 895 days (pp. 3–4, 7; f1–f3).
- GH200-integrated H100: two replacements / 608 configured GPUs over 146 days (same sections; f1–f2, f4).
- 11.7 million combined GPU-hours; mean utilization 51% / 41% (pp. 3–4; f2, f5).

## Methods and limits

Operational log extraction, event coalescing and propagation analysis; results are observations from one center, not a global life table. Prose replacement counts were checked on printed/PDF p. 7; table MTBE values are not needed for these facts. No annualized retirement rate is inferred from the short H100 window. The author version explicitly forbids redistribution.
