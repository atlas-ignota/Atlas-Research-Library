---
type: "source"
kind: "webpage"
title: "ARIAC 2025 documentation — Challenges and Scoring"
author: ["National Institute of Standards and Technology"]
publisher: "NIST"
link: "https://pages.nist.gov/ARIAC_docs/en/main/pages/challenges.html"
accessed: 2026-10-12
tier: 3
areas: ["Robotics and autonomous weapons"]
topics: ["Robot evaluation inputs, supervision and resource accounting"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# ARIAC 2025 documentation — Challenges and Scoring

## Provenance
Imported from `inbox/dot 2026-10-12/ARIAC Agility Challenges - Fault Signals and Best-Run Scoring.md`. The dot supplied the original reading draft; codex-1 checked f1 and f2 against primary-source text on 2026-10-12. Actual importer scope: Challenge page introduction and all four fault descriptions/handling guidance.

## Who is behind it
**Context supplied by the dot draft; affiliations and funding were not independently audited in this sample.** Read full Challenges, Scoring and Welcome prose on the main documentation branch. Welcome identifies ARIAC 2025; page date absent. No simulator executed, source audited or competition results verified. Primary benchmark-designer documentation; institutional interest in promoting measurement and manufacturing agility.

- Bibliographic/edition checks: Change unsupported kind documentation to webpage; omit issued: null; no identifier therefore bib: page.

## Facts
- Challenges enumerate four possible challenges: conveyor, voltage tester and vacuum-tool malfunctions, plus urgent orders (Challenges introduction). This is a specified fault family, not arbitrary unknown failures. Exact excerpt checked: "four possible challenges" (Challenges introduction, HTML lines 63–72). [Read source](https://pages.nist.gov/ARIAC_docs/en/main/pages/challenges.html). Source edition inspected; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f1
- Conveyor detection uses a status topic; gripper detection uses the response from the grasp service (respective sections). Some failures have explicit machine-readable signals rather than requiring unrestricted diagnosis. Exact excerpt checked: "response from the grasp service" (Conveyor/Vacuum Tool Malfunction, HTML lines 83–88 and 129–135). [Read source](https://pages.nist.gov/ARIAC_docs/en/main/pages/challenges.html). Source edition inspected; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f2

## Views
The authors named in frontmatter supply the source's views; discussion of weight and transfer below is the dot's analyst assessment retained by this importer.

Useful reproducible simulation design for recovery and scheduling. Library inference: best-run selection can obscure unreliable attempts; request all-run outcomes before drawing deployment-reliability conclusions. Known fault signals, simulated physics and chosen penalties also limit transfer to unannounced physical hazards. ^v1

## Retained draft observations
These statements came from the dot's reading and were not independently checked in this import. Their existing block IDs are preserved so later audits can address them.

- **Dot draft; not sampled in this import.** [Scoring](https://pages.nist.gov/ARIAC_docs/en/main/pages/scoring.html), Execution Score, takes the two best scores from five runs per trial. It does not average all attempts. ^f3
- **Dot draft; not sampled in this import.** Final scoring combines 80% weight for execution performance with 20% human evaluation, applied to rankings (Final Competition Score). It is not a calibrated reliability probability. ^f4
