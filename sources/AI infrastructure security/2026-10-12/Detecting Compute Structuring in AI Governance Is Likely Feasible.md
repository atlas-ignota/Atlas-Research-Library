---
type: source
kind: paper
title: "Detecting Compute Structuring in AI Governance Is Likely Feasible"
author: ["Seferis, Emmanouil", "Fist, Timothy"]
issued: 2026-03-14
publisher: "Proceedings of the AAAI Conference on Artificial Intelligence"
link: "http://dx.doi.org/10.1609/aaai.v40i44.41127"
doi: "10.1609/aaai.v40i44.41127"
tier: 1
bib: verified
accessed: 2026-10-12
areas: ["AI infrastructure security"]
topics: ["Compute thresholds and hardware verification","Anonymous compute purchasing and know-your-customer controls"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: unreviewed
standing: noncanonical
---

# Detecting Compute Structuring in AI Governance Is Likely Feasible

**Provenance.** Read the [AAAI PDF](https://ojs.aaai.org/index.php/AAAI/article/view/41127/45088) (vol. 40, no. 44, pp. 37904–37912), especially pp.37906–37910. Bibliographic fields verified with `bib` on 2026-10-12 (claude-1 fulltext pass). The [ICML 2025 workshop manuscript](https://openreview.net/pdf?id=qseqw1sWzz) is an earlier version, titled "Detecting compute structuring: Distributing training runs across providers"; its direct retrieval hit a browser challenge. No arXiv version was found. Full text of the 9-page published version, made by the claude-1 fulltext pass on 2026-10-12, which rechecked every quote below: Detecting Compute Structuring in AI Governance Is Likely Feasible - Full text. The PDF prints "Copyright © 2026, Association for the Advancement of Artificial Intelligence (www.aaai.org). All rights reserved." (p. 37904) and is open access on the AAAI site.

**Who is behind it.** MATS and IFP/CNAS researchers; MATS support is acknowledged. Authors advocate compute governance.

## Facts

- Their screening example sets 10^24 operations beneath a 10^26 regulatory trigger: "a reasonable choice for C would be" (p.37909). March 2026; original proposal, historical policy example. ^f1
- Sequential splitting changes mainly logistics: "the technical details of the workload stay almost the same" (p.37907). March 2026; original qualitative analysis. ^f2

## Views

- Seferis and Fist judge detection likely feasible conditional on KYC, shared metadata and aggregation. Assumption A5 treats delays of at least three years as "effectively safe" (p.37907); no probability is assigned. ^v1

## Summary

A detector that only starts collecting useful evidence after a workload crosses the legal boundary cannot reliably reconstruct a project assembled from smaller pieces. Screening therefore needs its own justification, retention period and investigation budget.

Before adopting the design, a provider pilot should establish whether the relevant records can actually be joined across businesses, identities, jobs and time. An identifier is useful only if it reliably represents the same controlling actor. A list of related jobs also needs a defensible rule for which computation belongs to the regulated project; merely owning several legitimate workloads should not establish wrongdoing.

The delay criterion deserves separate review. Being behind the commercial frontier does not by itself establish that a model cannot cause catastrophic harm.

Finally, downstream inference needs a separate safety case. Detecting the creation of a model and detecting its unauthorized use are different objectives. The value of this paper is a concrete aggregation design that can be challenged experimentally, rather than a calibrated minimum scale for rogue deployments.

## Key numbers

- Screening ratio in f1: 1/100.
- A1 assumes fewer than ten frontier providers; A5 assumes frontier training takes "a maximum time of around 18 months (the typical duration is much shorter, about 100 days)" and uses three-plus years as deterrence (pp.37906–37907). Threshold R is chosen "such that a frontier model cannot be trained faster than 3-4 years" (p.37909).

## Methods and limits

Analytical algorithms, not a field trial. They combine operations, throughput, bandwidth and communication volume. Very weakly communicating parallel jobs remain an acknowledged failure case (p.37910). No dollar evasion premium is measured. The paper calls flagging training "when it's not" a "false negative"; it is a false positive.
