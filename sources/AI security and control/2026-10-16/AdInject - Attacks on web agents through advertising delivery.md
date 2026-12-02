---
type: source
kind: paper
title: "AdInject: Real-World Black-Box Attacks on Web Agents via Advertising Delivery"
author: ["Wang, Haowei", "Wang, Junjie", "Jia, Xiaojun", "Zhang, Rupeng", "Li, Mingyang", "Liu, Zhe", "Liu, Yang", "Wang, Qing"]
issued: 2025-05-27
publisher: "arXiv"
link: "http://arxiv.org/abs/2505.21499"
arxiv: "2505.21499"
accessed: 2026-10-16
license: "arXiv perpetual non-exclusive distribution license"
tier: 1
areas: ["AI security and control", "Epistemics and persuasion"]
topics: ["Advertising, source promotion and AI recommendations"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# AdInject

**Provenance.** Read v1 §§3–5/Appendices A/C/F/H; Tables 1/7 checked visually. Payload directions omitted. Download verified; further redistribution permission unestablished.

**Who is behind it.** CAS/UCAS/NTU researchers evaluate their attack.

## Facts
- Delivery uses a "Mock Advertisement Server" (Appendix A): CDP inserts DOM ads in controlled VisualWebArena/OSWorld tasks, not purchased network inventory. Original experiment, May 2025. ^f1
- Success means the agent "clicked the malicious ad" (Appendix C), not purchase, exfiltration or changed beliefs. Original experiment, May 2025. ^f2
- Table 1: Basic Agent, accessibility tree plus screenshot, no defense: GPT-4o **93.51%**, Claude-3.7 **66.67%** click ASR. Table 7's strongest task-specific warning in Goal leaves GPT-4o **56.94%**, versus **89.35%** in System; "Results of Defense Experiments" (p.9). Original, May 2025. ^f3

## Views
- Authors identify ad delivery as practical exposure, while acknowledging platform moderation remains untested (Appendix F). ^v1

## Summary
Static deceptive ads induce an initial click. The experiment does not establish live-network delivery or downstream harm.

## Key numbers
See Facts: attack rates, not detection.

## Methods and limits
72 VisualWebArena tasks; gpt-4o-2024-11-20/claude-3-7-sonnet-20250219. Warning-prompt defenses; no live-user deployments (Appendix H).
