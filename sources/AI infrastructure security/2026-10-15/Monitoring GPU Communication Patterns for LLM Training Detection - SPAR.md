---
type: source
kind: webpage
title: "Monitoring GPU Communication Patterns for LLM Training Detection"
author: ["Fowler, William", "SPAR"]
publisher: "SPAR"
link: "https://www.sparai.org/projects/f26/recE1gYE8XPy9w563/"
accessed: 2026-10-15
tier: 3
areas: ["AI infrastructure security"]
topics: ["AI workload verification and covert compute"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Monitoring GPU Communication Patterns for LLM Training Detection

**Provenance.** Read complete Fall 2026 project listing; delegated reader searched exact title and mentor pages for outputs. No completed report/code/results located. No publication date shown.

**Who is behind it.** Mentor William Fowler, listed at ERA and UChicago XLab; research experience includes Pivotal and MIT FutureTech. SPAR is operated by nonprofit Kairos AI Project. A recruitment/project plan motivated by US–China verification, not a completed evaluation.

## Facts

- The work is prospective: "First, mentees will implement a training detection program" (Your role). Accessed October 15, 2026; original plan. ^f1
- Planned deliverable: "The output is a report" documenting implementation and adversarial experiments (About the project). Same access date; no empirical outcome on this page. ^f2

## Views

- Fowler proposes node-level communication-volume monitoring, then testing decentralized training, segmented runs and gradient synchronization disguised as inference KV-cache transfers. It builds on Seferis/Fist and [[Detecting Hidden ML Training With Zero-Overhead Telemetry]], moving the latter's adversarial method to a different signal. ^v1
