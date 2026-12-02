---
type: "source"
kind: "webpage"
title: "Duke Humanoid V2 — Hardware: Bill of materials"
author: ["General Robotics Lab, Duke University"]
publisher: "Duke University General Robotics Lab"
link: "https://generalroboticslab.github.io/Duke_Humanoid_V2_OpenSource/bom/"
accessed: 2026-10-12
tier: 3
areas: ["Robotics and autonomous weapons"]
topics: ["Robot hardware costs and manufacturing tradeoffs"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# Duke Humanoid V2 — Hardware: Bill of materials

## Provenance
Imported from `inbox/dot 2026-10-12/Duke Humanoid V2 Bill of Materials - Reference Build Costs.md`. The dot supplied the original reading draft; codex-1 checked f1 and f2 against primary-source text on 2026-10-12. Actual importer scope: Primary lab BOM page summary, actuator section, price-snapshot text.

## Who is behind it
**Context supplied by the dot draft; affiliations and funding were not independently audited in this sample.** Full bill-of-materials page and hardware overview read; no purchases, builds or performance replication. Primary lab reference design with identifiable line items, not an independently audited commercial production cost. September 19 is the price snapshot; overview updated September 22.

- September 19, 2026 is a component-price snapshot, not a verified page-publication date.
- Bibliographic/edition checks: Normalize kind documentation to webpage; 2026-09-19 explicitly labels price snapshot, not page publication date. Preserve snapshot in body; omit issued absent publication date. Decode literal Unicode escape in title.

## Facts
- Listed parts total $12,996.53, including 31 RobStride actuators costing $5,605 (BOM summary: 31 RobStride units). These are quasi-direct-drive units, not a universal harmonic-drive architecture. Exact excerpt checked: "31 RobStride units" (BOM summary, HTML lines 49–59). [Read source](https://generalroboticslab.github.io/Duke_Humanoid_V2_OpenSource/bom/). Source edition inspected; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f1
- CNC parts total $4,198.58 and electronics $2,814.85 (summary: 30 machined parts). Actuators are 43.1% and machining 32.3% of listed cost, independently calculated. Exact excerpt checked: "30 machined parts" (BOM summary, HTML lines 50–55). [Read source](https://generalroboticslab.github.io/Duke_Humanoid_V2_OpenSource/bom/). Source edition inspected; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f2

## Views
The authors named in frontmatter supply the source's views; discussion of weight and transfer below is the dot's analyst assessment retained by this importer.

Useful bottom-up counterpoint to generic humanoid BOM percentages. A single research build does not establish factory yields, industrial duty life, maintenance cost, dexterous-hand performance or a manufacturing learning curve. Supplier concentration remains design-specific. ^v1

## Retained draft observations
These statements came from the dot's reading and were not independently checked in this import. Their existing block IDs are preserved so later audits can address them.

- **Dot draft; not sampled in this import.** Overview excludes consumables, tools and shipping; it also requires external support equipment and a separate CUDA planner computer. The quoted parts total is not turnkey deployment cost. ^f3
- **Dot draft; not sampled in this import.** Sourcing flags actuators, cameras and machined parts as long lead time or supply risk (Sourcing), without quantified lead times or aggregate capacity. ^f4
