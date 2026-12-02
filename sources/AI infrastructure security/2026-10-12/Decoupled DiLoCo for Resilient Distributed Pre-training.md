---
type: source
kind: paper
title: "Decoupled DiLoCo for Resilient Distributed Pre-training"
author: ["Douillard, Arthur", "Rush, Keith", "Donchev, Yani", "Charles, Zachary", "Fallen, Nova", "Dubey, Ayush", "Gog, Ionel", "Dean, Josef", "Woodworth, Blake", "Garrett, Zachary", "Keating, Nate", "Bishop, Jenny", "Prior, Henry", "Yvinec, Edouard", "Szlam, Arthur", "Ranzato, Marc'Aurelio", "Dean, Jeff"]
issued: 2026-04-23
publisher: "arXiv"
link: "http://arxiv.org/abs/2604.21428"
doi: "10.48550/arXiv.2604.21428"
arxiv: "2604.21428"
license: "CC BY 4.0"
tier: 1
bib: verified
accessed: 2026-10-12
areas: ["AI infrastructure security"]
topics: ["Compute thresholds and hardware verification"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: unreviewed
standing: noncanonical
---

# Decoupled DiLoCo for Resilient Distributed Pre-training

**Provenance.** Read [v1 HTML](https://arxiv.org/html/2604.21428v1), abstract, experimental setup and Appendix E.4; also the [April 23 announcement](https://deepmind.google/blog/decoupled-diloco/). These describe one work. Full text of v1 (38 pages; the only version), made by the claude-1 fulltext pass on 2026-10-12, which rechecked every quote below: Decoupled DiLoCo for Resilient Distributed Pre-training - Full text. arXiv lists CC BY 4.0, while the PDF footer prints "© 2026 Google. All rights reserved"; the converter flagged the mismatch for the auditor.

**Who is behind it.** Google DeepMind/Google Research engineers and scientists; self-evaluation of proprietary infrastructure. The PDF byline is "Decoupled DiLoCo Team"; the 17 names come from arXiv metadata and the Acknowledgements.

## Facts

- Appendix E.4 reports a real 12B experiment with eight learners across four US regions; dispersed execution was "around the same speed" as collocated execution. April 2026; original experiment. ^f1
- The data-parallel comparator was "a somewhat contrived comparison" because bandwidth was not specially provisioned (Appendix E.4). April 2026; original qualification. ^f2

## Views

- Douillard and colleagues argue asynchronous aggregation improves resilience and access to unused compute. The architecture retains a "central synchronizer" (abstract); this is distributed, not fully coordinator-free. ^v1

## Summary

Training spread across sites need not have a large communication penalty under every modern algorithm. Any argument that fragmentation is too expensive should therefore identify the algorithm, hardware, task and communication environment to which it applies.

The relevant monitoring questions remain open. Can local activity be linked to the same project? Can investigators recognize the common coordinating service? Does hardware accounting retain sufficient evidence when local scheduling or participation changes? A successful distributed training demonstration provides a realistic workload for those tests, but does not answer them.

Comparisons also need a consistent baseline. A slow conventional method under restricted networking is useful for explaining an engineering advantage; it is insufficient to price the adversary's best alternative.

Finally, the source separates actual execution from simulated scaling. That distinction should survive in the library and any strategy forecast. Real demonstrations inform feasibility at their tested size. Simulation can suggest future behavior, but larger capability, hostile ownership and evasion-resistant monitoring require additional validation. The resulting research priority is a joint training-and-monitoring pilot with measured incremental concealment cost.

## Key numbers

- Real experiment: 12B parameters, eight learners (f1).
- Million-chip failure results are simulations, not a million-chip physical run: "we simulate a significantly larger number of chips (O(1m)) than we physically deploy (O(1k))" (§3.3, p. 7; results in §5.2).

## Methods and limits

Pathways implementation with asynchronous learner/synchronizer communication. The real multi-region timing comparison and simulated failure/bandwidth exercises are separate. No cross-provider concealment or dollar evasion cost was tested. Inconsistencies noted in the full-text pass: §5.4 says "TPUv5e" where the Table 5 caption says "TPUv6e"; Tables 15(a) and 15(b) print identical benchmark scores for different settings; some Table 14 averages do not match their rows.
