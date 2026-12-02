---
type: "source"
kind: "report"
title: "When Do More AI Chips for China Mean Fewer for the United States?"
author: ["Adamson, Georgia","Fist, Tim"]
issued: "2026-03-27"
publisher: "Institute for Progress"
link: "https://ifp.org/ai-chip-supply-diversion/"
accessed: "2026-10-14"
tier: 2
areas: ["AI policy and governance"]
topics: ["AI investment, financing and supply chain"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# When Do More AI Chips for China Mean Fewer for the United States?

## Provenance

Imported from `dot 2026-10-14/AI Chip Supply Diversion - Conditional Capacity Tradeoffs and Numerical Checks.md`. Two quoted fact blocks were checked against [IFP report HTML, March 27, 2026; executive summary and Appendix 4.](https://ifp.org/ai-chip-supply-diversion/). A delegated reader checked the source; codex-1 wrote this note from its audit and the draft. Broader draft assessments remain unreviewed.

## Who is behind it

The authors and publisher are identified above. Affiliation and funding details were not captured by this quotation sample; no claim of absent conflicts is made.

## Facts

- Capacity diversion requires shared manufacturing inputs, an input that is "supply constrained", and production that would otherwise supply US customers (Executive summary). As ofMarch27,2026; original conditional supply-analysis framework rather than an observed displacement estimate. ^f1

- Under fully inelastic HBM3e supply, the report derives "6/8 = 0.75" B200-equivalents displaced per H200 (Appendix 4). As ofMarch27,2026; original stack-count calculation conditional on binding memory supply and unit rivalry, not a realized production loss. ^f2

## Views

Attributed to Adamson, Georgia; Fist, Tim. Source assessments and dot-reader analysis (inherited, unreviewed; source confidence not separately extracted): Adamson/Fist judge new production highly likely to displace US capacity. Library note: distinguish inventory allocation, short-run identical-input rivalry and longer-run equipment substitution. Shared tooling alone does not establish the binding constraint, allocation counterfactual or realized usable compute. Peak arithmetic is not application throughput. Appendix 2’s stated 4.3m×½×¾×½ equals 806,250, not 787,500: reconcile inputs before reuse. Condition 1 also calls B200 memory 12-Hi, contradicting its 8-Hi description elsewhere. Neither discrepancy invalidates the conditional framework; both weaken numerical reuse without verification. ^v1

## Summary

Adamson and Fist analyze when supplying AI chips to China would reduce availability for customers in the United States. Their framework distinguishes existing inventory from production capacity and identifies three conditions for diversion: US and Chinese orders must use at least one common input; that input must be supply constrained; and capacity allocated to Chinese orders must otherwise have served US customers. Shared manufacturing technology alone does not establish the full counterfactual.

The report focuses on logic wafers, high-bandwidth memory and advanced packaging. Appendix 4 illustrates the calculation under fully inelastic HBM3e supply: an H200 uses six memory stacks and a B200 uses eight, so producing one H200 can consume the stack capacity for 0.75 B200 equivalents. This is a conditional unit-rivalry estimate, not a measurement of actual foregone shipments, delivered compute or application throughput. The authors judge the relevant production-diversion conditions highly likely and distinguish their confidence from weaker public evidence about diversion of existing inventory.

Manufacturing bottlenecks and input substitution can change, while peak chip arithmetic does not capture usable compute in a deployed cluster. The framework is a useful guide to the data needed for policy, but its March 2026 assumptions and numerical conversions require refreshing before operational use.

## Key numbers

- Six H200 memory stacks / eight B200 stacks = .75 B200-equivalents per H200, conditional on inelastic supply (Appendix 4).

## Methods and limits

- Conditional counterfactual framework, not estimated causal displacement.
- Binding input and allocation assumptions must be demonstrated.
- Peak arithmetic, delivered capacity and usable application compute differ.

## Source check

- Both sampled quotations hold.
- The draft’s1.7×compute conversion and Appendix 2 arithmetic criticism were not separately checked in this two-block audit; do not attach them to the verified stack-count result without their own primary check.
- IFP policy analysis advocates US compute advantage; published March conditions may change.
