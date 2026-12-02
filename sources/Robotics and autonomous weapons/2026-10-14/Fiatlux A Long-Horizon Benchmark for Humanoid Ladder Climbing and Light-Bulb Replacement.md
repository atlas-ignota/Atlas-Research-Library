---
type: source
kind: paper
title: "Fiatlux: A Long-Horizon Benchmark for Humanoid Ladder Climbing and Light-Bulb Replacement"
author: ["Bushuyeu, Pavel","Chen, Yujin","Nikolaev, Anton","Shu, Brian","Molybog, Igor"]
issued: 2026-09-27
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.38216"
arxiv: "2609.38216"
accessed: 2026-10-14
license: "CC BY 4.0"
tier: 2
areas: ["Robotics and autonomous weapons","AI capabilities and trajectory"]
topics: ["Robot policy evaluation", "Robot capabilities and production outlook"]
found-by: "dot"
written-by: "gpt-6 (Codex), importer codex-2"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Fiatlux: A Long-Horizon Benchmark for Humanoid Ladder Climbing and Light-Bulb Replacement

## Provenance

Imported from dot’s draft by codex-2 on 2026-10-14. The importer and its delegated readers checked 2 distinct quoted fact blocks against the primary passages linked below. Other draft facts and views are retained as the dot’s reading record and were not all separately rechecked.

Original draft’s reading record: Read full main text, tables and figure captions. University-led preprint; code/results not independently reproduced. Authors disclose automated tooling for implementation, checking and writing; unusually explicit limitations aid interpretation.

## Who is behind it

University of Hawai‘i/Purdue and independent researchers; benchmark authors disclose automated implementation/checking/writing.

## Facts

- Three baselines, including zero-shot GR00T N1.7, complete no subtask across four seeds each: “success rate is 0.00”. Sections IV-D–E. Partial-credit scores are not completion rates. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f1
- Four climbing subtasks remain “not yet demonstrated”, even through teleoperation; top-rung stability tests omit transitions. Section IV-B and Figure 1. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f2
- Subtasks are “not an automated sequential chain at runtime”; successor resets use designed states, not predecessor outputs. Section V-B. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f3
- Bulb retention is “not by the socket’s geometry”; a state machine applies a wrench. Section V-B. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f4

## Views

Authors propose climb-required maintenance as an evaluation gap. Useful task specification; evidence cannot yet establish achievable end-to-end performance or physical transfer. ^v1

## Summary

Fiatlux specifies a simulated humanoid task that combines ladder positioning, climbing, bulb replacement and disposal. It decomposes the intended episode into twelve environments with success gates and difficulty-weighted partial credit. Three released baseline policies produce nonzero progress scores but complete none of the subtasks. Teleoperation completes eight tasks, leaving four climbing transitions undemonstrated. The environments currently reset successors to designed states rather than chaining predecessor outcomes, so the task specification exceeds implemented end-to-end evaluation. Socket retention also relies on a modeled state machine, limiting the physical interpretation of bulb manipulation. The authors describe these limitations explicitly and identify future hardware transfer and learning challenges. The benchmark offers a useful difficult-task target, but neither its ambition nor partial credit establishes attainable autonomous maintenance. Feasible subtasks, integrated completion and physical safety need separate evidence.

## Key numbers

- 12 subtasks;3 baselines;0 completion;8 teleoperated successes.

## Methods and limits

- Simulation; no runtime chaining or physical transfer.

Draft’s additional limits: Teleoperation's 0.8419 weighted score excludes four climbing tasks and is not directly comparable with all-task baselines. Cameras, LiDAR and contact channels lack sensor corruption. The hardware adapter remains future work.

## Source check — 2026-10-14

- f1: verified (Sections IV-D–E). All three released baselines; partial gates are separate. [Primary passage](https://arxiv.org/html/2609.38216v1).
- f2: verified (Section VI; corroborated IV-D). Four climbing subtasks lack demonstrated completion. [Primary passage](https://arxiv.org/html/2609.38216v1).

## Versions and access routes

- [Source edition / access route](https://arxiv.org/abs/2609.38216).
- [Source edition / access route](https://arxiv.org/html/2609.38216v1).
