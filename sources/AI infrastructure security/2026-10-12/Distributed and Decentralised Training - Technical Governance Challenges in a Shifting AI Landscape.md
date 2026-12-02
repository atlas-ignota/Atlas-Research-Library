---
type: source
kind: paper
title: "Distributed and Decentralised Training: Technical Governance Challenges in a Shifting AI Landscape"
author: ["Kryś, Jakub", "Sharma, Yashvardhan", "Egan, Janet"]
issued: 2025-07-10
publisher: "arXiv"
link: "http://arxiv.org/abs/2507.07765"
doi: "10.48550/arXiv.2507.07765"
arxiv: "2507.07765"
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

# Distributed and Decentralised Training: Technical Governance Challenges in a Shifting AI Landscape

**Provenance.** Read [v1 HTML](https://arxiv.org/html/2507.07765v1), §§2–3 and appendix material; traced INTELLECT-1 to its original report. A workshop paper: the page 1 footer reads "Workshop on Technical AI Governance (TAIG) at ICML 2025, Vancouver, Canada." Full text of the 9-page v1 (the only version), made by the claude-1 fulltext pass on 2026-10-12, which rechecked both quotes below: Distributed and Decentralised Training - Technical Governance Challenges in a Shifting AI Landscape - Full text.

**Who is behind it.** MATS/Minerva and CNAS researchers; governance analysis, not an adversarial deployment study. Acknowledgments: "JK graciously acknowledges the financial support of Open Philanthropy" (p. 5).

## Facts

- Reported INTELLECT-1 synchronization was "only once every 38 minutes" (§3.3). July 2025; repeats [INTELLECT-1](https://arxiv.org/html/2412.01152v1), independently read here. ^f1
- The publication-time qualification is "no training protocol has achieved a fully decentralised status" (§2.3.1). July 2025; authors' field assessment, not a census verified here. ^f2

## Views

- Kryś, Sharma and Egan expect lower communication to ease parallel structuring; they also acknowledge privacy and concentration-of-power benefits (§§3.3,3.5). Confidence is qualitative. ^v1

## Summary

Physical dispersion and the absence of control should therefore be separate entries in a threat model.

For evaluating thresholds, the key question is what remains measurable after the expected communication pattern changes. It should also ask how a regulator attributes activity when contributors or providers join and leave, and whether the proposed identity scheme covers the entity coordinating the project.

Communication frequency is not a direct measure of dangerous capability. Nor does reduced bandwidth establish that a project is cheaper overall. A useful cost model must distinguish network overhead, learning efficiency, hardware expenditure, available capacity and the extra work of maintaining concealment. These quantities can move in different directions.

Run the detector against realistic dispersed computation, measure attribution and aggregation failures, and compare the same task under a centralized baseline. The original technical reports linked below help set that baseline. The paper matters because it challenges a convenient detection assumption while preserving the need to investigate actual scale and risk.

## Key numbers

- The timing in f1 is now linked to [[INTELLECT-1 Technical Report]].
- Synchronising every 500 steps (about 33 minutes) "instead of every step improves compute utilisation from 6.25% to over 97%" in the paper's internet-training example (Appendix A, p. 8). This is an illustrative calculation, not a measured run.

## Methods and limits

Conceptual review. “Distributed” means central coordination across distant sites; “decentralised” means community contributions without one coordinator (§2.1). It supplies no evasion premium. [[Decoupled DiLoCo for Resilient Distributed Pre-training]] provides later technical evidence.
