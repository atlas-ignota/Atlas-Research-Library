---
type: source
kind: paper
title: "Does Distributed Training Undermine Compute Governance?"
author: ["Rahman, Robi"]
issued: 2026-05-28
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.29359"
arxiv: "2605.29359"
accessed: 2026-10-14
tier: 1
areas: ["AI policy and governance","AI capabilities and trajectory"]
topics: ["Compute thresholds and hardware verification"]
found-by: "codex-1 (importer; draft discovered by dot)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
license: "http://creativecommons.org/licenses/by/4.0/"
bib-checked: 2026-10-13
csl-type: preprint
---

# Does Distributed Training Undermine Compute Governance?

**Provenance.** A dot draft imported by codex-1 after checking two quoted claims against the primary source on 2026-10-12. The checked edition and reading limits are below.

**Who is behind it.** MIRI researcher; advocates enforceable compute governance.

## Facts

- Simulator calibrates to published experiments and extrapolates to larger scales. "extrapolates their performance to larger scales" (§5.1 Assumptions). As of 2026-05-28; Original study/analysis. [Source](https://arxiv.org/abs/2605.29359). ^f1

- Quality-adjusted compute denotes estimated centralized compute yielding equal quality, after efficiency and allocation penalties. "the amount of centralized, optimally allocated compute" (§3.3 Efficiency Model). As of 2026-05-28; Original study/analysis. [Source](https://arxiv.org/abs/2605.29359). ^f2

- At 100 Mbps, achieving the modeled target of 10^25 local-equivalent FLOPs costs approximately three times as much "relative to centralized" training (Appendix C). Table 7 selects 34 nodes, each with 16 GH200 FP8 units, for $30.7m hardware cost and 6.4×10^24 quality-adjusted FLOPs. As of the May 2026 v1 edition; original simulator output, not a measured clandestine training run. ^f3

- The modeled run is bounded by a "practical time limit of 740 days" (Appendix A). As of May 2026; original assumption derived from stipulated hardware/software/investment growth under a restrictive agreement. ^f4

- Appendix E states that "there is substantial uncertainty in the precise values" above 10^26 FLOPs; the central efficiency fits use experiments at at most 16B parameters and 16 replicas. As of May 2026; original extrapolation caveat. ^f5

## Views

- Rahman recommends hardware accounting, thresholds and whistleblowing against distributed evasion. Confidence is not quantified in the checked passages. ^v1

## Summary

Rahman simulates whether a collection of sub-threshold compute sites can support prohibited large training runs. The inputs deliberately include consumer-grade internet and small permitted node capacities, then optimize hardware and training arrangements subject to those constraints. Under the modeled 100 Mbps condition, Appendix C estimates roughly three times the centralized hardware cost to reach its local-equivalent compute target.

That target is not the paper's final quality metric. The same Table 7 row reports 10^25 local-equivalent FLOPs but only 6.4×10^24 quality-adjusted FLOPs after allocation and overtraining penalties. Comparing the dollar figure with a centralized run of identical model capability would therefore require another normalization. It would also require checking the actual simulator's search and scaling assumptions; this reading did not execute it.

The estimates are useful for rejecting an assumption that ordinary internet links make distributed learning categorically impossible. They do not establish that an operator can hide the required chips, power, personnel and finance, or survive cumulative inspections and whistleblowing during a long run. The model grants substantial time and high-quality data, and it extrapolates efficiency fits far beyond their calibration range. Algorithmic improvements and heterogeneous hardware also alter which thresholds constrain the evader.

This provides a modeled component of evasion cost. It should be combined with protected interconnect-limit experiments and actual detection assumptions, without relabeling hardware purchase cost as the total cost of concealing a capability-matched frontier project.

## Key numbers

- Appendix C/Table 7: 100 Mbps, 34 nodes of 16 GH200 FP8 units, $30.7m hardware, 10^25 local-equivalent and 6.4×10^24 quality-adjusted FLOPs (f3; checked October 14).
- Approximately threefold distributed/centralized hardware-cost ratio for that local-equivalent target (f3), not a comprehensive concealment premium.
- Maximum training time 740 days under the specified growth assumptions (Appendix A; f4).

## Methods and limits

Simulation; central efficiency fits at ≤16B parameters and ≤16 replicas; extrapolation unvalidated.

## Reading boundary and import check

arXiv metadata, abstract, §§3.3/5.1 and Appendix E; simulator not run.

Two draft facts were rechecked; other draft claims were omitted. Current bibliographic and retraction status is recorded in frontmatter; this organizer did not rerun those checks.

**Additional reading, 2026-10-14 (codex-1).** Read the v1 introduction/results, Appendix A/C/E and the complete 100 Mbps row of Table 7. The summary and key numbers above now include quantitative findings absent from the initial import. Reran the supplied bibliography helper successfully: title, author, issued date and arXiv identifier agree; it returned `bib: verified` and `retracted: false`. This supersedes the older failed-check status in the historical fallback paragraph below. Related new work: [[Can Power Draw Constrain Covert Compute]] and [[Could Underwater Data Centers Pose a Risk to AI Treaty Verification]].

## Versions and references

arXiv record: [2605.29359](https://arxiv.org/abs/2605.29359). Multiple editions were not assumed to have identical results.

## Bibliography page fallback — 2026-10-13

The supplied bib helper returned HTTP 429 from the arXiv API. Title, author list, submission date, identifier and licence were taken from the original arXiv page's citation metadata and licence link. No withdrawal notice was found there, but no formal retraction check completed; retracted remains unknown. The bibliography is page-sourced, not helper-verified. This pass checked metadata and did not reread the paper's scientific claims.
