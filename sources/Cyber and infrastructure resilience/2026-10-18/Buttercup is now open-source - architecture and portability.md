---
type: "source"
accessed: "2026-10-18"
areas: ["Cyber and infrastructure resilience"]
topics: ["AI security remediation workflows and verification"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "post"
title: "Buttercup is now open-source!"
author: ["Brown, Michael"]
issued: "2025-08-08"
publisher: "Trail of Bits"
link: "https://blog.trailofbits.com/2025/08/08/buttercup-is-now-open-source/"
tier: 2
---

# Buttercup is now open-source!

**Provenance.** Read the complete original release article and current standalone repository README. Found through the competition results and finalist materials. The maintained standalone repository is [trailofbits/buttercup](https://github.com/trailofbits/buttercup); semifinal/final archives are different releases of the system.

**Who is behind it.** Michael Brown writes for the system's developer, Trail of Bits. First-hand architecture/release evidence with commercial incentives and favourable claims about usability; no independent deployment evaluation.

## Facts

- Buttercup combines OSS-Fuzz/ClusterFuzz-based discovery using libFuzzer/Jazzer, contextual analysis via tree-sitter/CodeQuery, orchestration and a patch system using "seven distinct AI agents" (How Buttercup works). Original August 2025 design description. ^f1
- It accepts an "OSS-Fuzz-compatible source code repository" and validates candidate fixes against crash inputs and other functions (pipeline description). Original declared interface; existing harness/build infrastructure is part of the input, not autonomously created from arbitrary software. ^f2
- The standalone release lists eight cores, 16 GB RAM and 100 GB free storage, plus a paid model API; the demo uses an "intentionally inserted vulnerability" (Getting started). As of release, corroborated by current README requirements on 2026-10-18; its under-ten-minute demo is seeded, not a real upstream zero-day. ^f3
- Competition archives are distinguished from the standalone version: "We are not actively maintaining these versions of Buttercup" (What's next). Original release qualification; it refers to competition submissions and must not be applied to all Buttercup development. ^f4

## Views

- Brown argues that conventional security tools plus specialised AI agents can produce useful repairs, and presents standalone operation as accessible to individual projects. These are developer assessments without an adopter census. ^v1

## Summary

The runner-up system decomposes discovery, source-context retrieval and patching. Crashing inputs are deduplicated before repair agents run, and candidate patches are rebuilt and tested. The release is useful evidence that portability work accompanied open-sourcing: the separately maintained standalone version does not depend on the defunct competition control plane.

## Key numbers

- Seven patch agents; minimum eight cores/16 GB/100 GB in the release article.
- For measured final operating cost, use [[SoK - DARPA AIxCC competition design and lessons]] and [[AIxCC winners presentation - cost and task definitions]], not the demo runtime.

## Methods and limits

- Developer description and seeded demonstration, not independent arbitrary-project testing.
- No named medical/industrial maintainer operating Buttercup is identified here.
- Source release and machine requirements do not establish regular use in a maintenance workflow.
