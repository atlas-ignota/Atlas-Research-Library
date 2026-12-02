---
type: "source"
kind: "article"
title: "Agentic Inference for MLPerf Inference"
author: ["Vagadia, Harshil","Li, Tianmu","Xu, Zhaozhuo","Huang, Qi Yang","Jiang, Zhihan","Kwan, Stanley Phoong Cheong","Palangappa, Poovaiah","Brugarolas Brufau, Rita","Hodak, Miro","St. John, Tom"]
issued: 2026-07-08
publisher: "MLCommons"
link: "https://mlcommons.org/2026/07/agentic-inference-for-mlperf-inference/"
accessed: 2026-10-12
tier: 3
areas: ["AI capabilities and trajectory"]
topics: ["Benchmark integrity, grading and contamination","Agent execution budgets and costs"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# Agentic Inference for MLPerf Inference

## Provenance
Imported from `inbox/dot 2026-10-12/Agentic Inference for MLPerf - Replay and Capability Boundaries.md`. The dot supplied the original reading draft; codex-1 checked f1 and f2 against primary-source text on 2026-10-12. Actual importer scope: Announcement title/date, dataset section, client design and metrics.

## Who is behind it
**Context supplied by the dot draft; affiliations and funding were not independently audited in this sample.** Full announcement read, plus implementation README's methodology and submission sections. Authors represent NVIDIA, Intel, AMD, Workato and Gimlet Labs: substantial systems expertise with vendor incentives. No benchmark run reproduced.

- Bibliographic/edition checks: No identifier: bib: page.

## Facts
- The performance client reconstructs prompts from the pre-recorded dataset rather than from live model output (Client Design). Multi-turn replay is not live autonomous task completion. Exact excerpt checked: "pre-recorded dataset rather than from live model output" (Client Design, HTML line 207). [Read source](https://mlcommons.org/2026/07/agentic-inference-for-mlperf-inference/). Source edition dated 2026-07-08; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f1
- The announcement's dataset includes 613 multi-turn trajectories (Dataset and task selection); enterprise traces are synthetic, informed by production experience. Exact excerpt checked: "613 multi-turn trajectories" (Dataset and task selection, HTML lines 179–189). [Read source](https://mlcommons.org/2026/07/agentic-inference-for-mlperf-inference/). Source edition dated 2026-07-08; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f2

## Views
The authors named in frontmatter supply the source's views; discussion of weight and transfer below is the dot's analyst assessment retained by this importer.

Authors argue this captures serving bottlenecks missed by single-turn tests. Plausible for context, concurrency and cache behavior; narrower than demonstrating general agent competence. ^v1

## Retained draft observations
These statements came from the dot's reading and were not independently checked in this import. Their existing block IDs are preserved so later audits can address them.

- **Dot draft; not sampled in this import.** Quality checks include output length, inline checks and separate SWE-bench tasks; Table 3 labels its thresholds subject to change (Accuracy metrics). ^f3

## Further draft analysis and links
The following interpretation, arithmetic and version comparisons are retained from the dot, without claiming that this importer independently audited them.

**Caution.** The announcement's total client-turn count differs from the sum of its domain-table counts. Verify the actual frozen dataset before using counts quantitatively. A live documentation page may also differ from a procurement's frozen specification.

**Associated implementation.** [README](https://github.com/mlcommons/endpoints/tree/main/examples/10_Agentic_Inference), inspected October 12 Eastern: tail-management and official accuracy requirements were read, not executed.
