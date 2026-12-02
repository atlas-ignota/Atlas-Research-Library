---
type: source
kind: paper
title: "The Impact of Approximation on Algorithmic Progress"
author: ["Li, Jeffery", "Lynch, Jayson", "Olina, Liva", "Chen, Cecilia", "Lucas, Andrew", "Thompson, Neil"]
issued: 2026-04-30
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.00220"
accessed: "2026-10-12"
tier: 2
arxiv: "2605.00220"
version-read: "v1"
areas: ["AI capabilities and trajectory"]
topics: ["Algorithmic efficiency and compute scale"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
license: "arXiv.org perpetual non-exclusive license"

imported-from: "dot 2026-10-12/Impact of Approximation on Algorithmic Progress - Historical Gains versus AI Forecasts.md"
csl-type: preprint
---

# The Impact of Approximation on Algorithmic Progress

**Provenance.** Imported from the dot draft after two primary-source fact checks on 2026-10-12. Reading scope: Metadata/abstract, theoretical results and Methods scope/data-collection passages; no algorithm-proof audit.

**Who is behind it.** MIT CSAIL researchers analyzing historical approximation algorithms.

## Facts

- Survey starts with 118 problems and retains 332 approximation algorithms over 28 relevant problem families. "332 approximation algorithms" (Methods, Scope/Data Collection). As of 2026-04-30. original [Source](https://arxiv.org/html/2605.00220v1). ^f1
- Runtime comparisons exclude constants and lower-order terms. "ignoring constant factors and lower-order terms" (Methods, Data Collection). As of 2026-04-30. original [Source](https://arxiv.org/html/2605.00220v1). ^f2

## Views

- Authors use historical approximability to question broad expectations of guaranteed efficient AI solutions. Confidence/weight is limited by the reading scope above. [Source](https://arxiv.org/html/2605.00220v1). ^v1

## Summary

**Import synthesis.** The following summary transforms the supplied dot draft and the checked passages; details explicitly attributed to the draft were not independently rechecked in this pass.

The study extends prior histories of exact algorithms to approximation, recording runtime and error trade-offs across inherited problem categories. Many categories lack qualifying approximate solutions, while useful gains can be large where they occur. Runtime comparisons use asymptotic models, so estimated speedups are not measured wall-clock benchmarks. The authors distinguish different error allowances and report a shift toward linear-time algorithms. Their AI implications depend on how well these conventional problems represent relevant neural-network tasks. Worst-case guarantees also differ from typical-distribution performance. The evidence is valuable for bounding algorithmic-efficiency claims, without directly estimating language-model improvement rates, frontier training economics or general research-automation capability.

The supplied draft additionally reports a survey denominator of 118 inherited problem families and 332 approximation algorithms. Sixty families lacked collected approximations and another thirty lacked variants relevant to the analysis, leaving twenty-eight families. That filtering matters because absence from the dataset can reflect limited research interest rather than an impossibility result. The draft also reports that approximation increased the linear-time share from 35% to 43%; its stated 23% increase is relative, not a twenty-three-percentage-point change. Annualized gains were uneven. These details retain the draft's historical interpretation while keeping a clear boundary around AI extrapolation: guarantees for selected conventional problems do not by themselves establish practical performance, usefulness or progress rates for learned systems.

## Key numbers

- 118 problems; 332 algorithms; 28 relevant families.

## Methods and limits

- Historical literature dataset; asymptotic/error filters and inherited taxonomy.

## Source check

Checked only the two Facts retained above. Views and Summary retain the draft contributor's synthesis, with unsampled summary details explicitly attributed. Only the two Facts were independently checked against primary text in this pass; the complete original draft is archived. Two draft facts checked in primary text.

Bibliography and retraction status await the Claude bib pass; identifiers have not been registry-verified by this Codex importer.

## Bibliographic verification

On 2026-10-13, the supplied bibliography helper verified identifier 2605.00220 and returned `retracted: false`. This pass read the registry output; the paper body was not reread. Existing edition-specific reading evidence remains dated to its original pass.
