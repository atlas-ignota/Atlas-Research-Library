---
type: "source"
kind: "report"
title: "Large Load Disturbance Performance: Impact Analysis and Ride-Through Recommendations"
author: ["North American Electric Reliability Corporation"]
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/globalassets/who-we-are/standing-committees/rstc/llwg/draft_llwg_white_paper_large_load_disturbance_performance_tosubmit.pdf"
accessed: "2026-10-14"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Large computational loads, ride-through and grid stability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Large Load Disturbance Performance: Impact Analysis and Ride-Through Recommendations

**Provenance.** Official LLWG draft PDF reached through the public July-comment announcement. **Edition unresolved:** the file available on October 14 says DRAFT and "December 10, 2026" on its cover, a future date. No earlier Wayback capture was found. Issued is deliberately omitted; this is not certified as the July edition. Read event narratives (printed pp.1–12), recommended capability/cluster modeling (pp.38–39,44–45) and event-analysis discussion (p.43); other sections were skimmed.

**Who is behind it.** NERC LLWG with event-analysis contributions. Operator-derived synthesis with recommendations; neither a final issued report nor a Reliability Standard.

## Facts
- It describes Northern Virginia's affected fleet as "primarily conventional data centers" (p.1, as of April 2026). Original characterization; not evidence that AI training caused these faults. ^f1
- It reports about 1,800 MW reduction in the February 17, 2025 event across 18 substations and 44 transformers. Quote: "1,800 MW" (p.3). Original operator-derived compilation; PJM's August article instead rounds that event to about 1,500 MW. ^f2
- It counts 32 ERCOT ≥100-MW events through April 2026, four involving non-computational loads and the remainder crypto. Quote: "32" (p.8). Original compilation extending the January review's earlier window. ^f3

## Views
- LLWG recommends a validated national ride-through floor, entire-reclosing-sequence coverage, site models including dip-count logic, reserves for credible cluster loss, and a path for existing sites (pp.38–39,44–45). These are draft recommendations, with no implementation claim. ^v1

## Summary
The draft broadens the event record beyond Virginia: crypto load loss in ERCOT and conventional centers near Columbus also show shared disturbance exposure. It argues that the relevant contingency is a cluster sharing electrical exposure, rather than the largest individual site. Its recommendations would require site-specific modeling and consider the installed fleet. The ambiguous edition date limits any claim about when its detailed findings became public.

## Key numbers
- February Virginia: ~1.8 GW; May 3, 2025: ~540 MW; June 19, 2025: ~1.3 GW (p.3). These are separate events, not additive exposure.

## Methods and limits
- Compilation and engineering recommendations, not an attack experiment. Graphs were not independently digitized. The document does not include July 22, 2026 in the read event narrative; do not use it as that event's final review. Preserve conflicting February magnitudes and the future cover date pending authoritative clarification.
