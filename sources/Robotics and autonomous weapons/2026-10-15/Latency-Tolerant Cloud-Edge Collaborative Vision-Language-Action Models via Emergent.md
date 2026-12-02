---
type: "source"
kind: "paper"
title: "Latency-Tolerant Cloud-Edge Collaborative Vision-Language-Action Models via Emergent Representational Specialization"
author: ["Peng, Daojie","Ma, Fulong","Wang, Bingtao","Wang, Sheng","Ma, Jun"]
issued: "2026-08-01"
publisher: "arXiv"
link: "http://arxiv.org/abs/2608.00569"
arxiv: "2608.00569"
accessed: "2026-10-15"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Real-time robot inference and network delay"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Latency-Tolerant Cloud-Edge Collaborative Vision-Language-Action Models via Emergent Representational Specialization

**Provenance.** Imported from dot draft; codex-2 checked two primary-source fact blocks on 2026-10-15. 

**Who is behind it.** HKUST/Shandong developer preprint; no funding declaration located. Simulation and a small hardware check.

## Facts

- LIBERO evaluation uses 50 trials per task and three seeds for CloudEdgeVLA ; baseline entries are point estimates. Source text: "50 trials per task" (§4.2). source edition 2026-08-01; original documented statement; checked 2026-10-15. ^c2i-20261015-083-f1
- Hardware evaluation has 10 trials per variant . At 1,000ms added latency, static/dynamic success is 80%/70% versus VLASH's 0%/0% . Source text: "10 trials per variant" (§4.5). source edition 2026-08-01; original documented statement; checked 2026-10-15. ^c2i-20261015-083-f2

## Views

Authors argue paired-frame training creates delay-tolerant cloud representations while local vision corrects actions. Results support tested delays, not unrestricted communication independence. ^c2i-20261015-083-v1

## Summary

The hardware edge is an RTX5080 workstation, not a low-power onboard platform. Added round-trip delay excludes native sensing, transport and inference latency; zero added delay is not instantaneous control.

A pick-and-place task with small target displacement does not establish field reliability. Successful manipulation is not a collision, force or safe-stop metric.

Mechanism diagnostics cover eighty demonstration states and preserve proprioception; they are not closed-loop safety trials. Training uses two backbone passes, increasing compute.

Evaluate sustained outages, stale task changes and fallback transitions before treating non-blocking inference as safe deployment.

## Key numbers

- LIBERO evaluation uses 50 trials per task and three seeds for CloudEdgeVLA ; baseline entries are point estimates. (§4.2).
- Hardware evaluation has 10 trials per variant . At 1,000ms added latency, static/dynamic success is 80%/70% versus VLASH's 0%/0% . (§4.5).

## Methods and limits

Dot reading record: Read v3 text, tables and appendices; figures/code uninspected. HKUST/Shandong developer preprint; no funding declaration located. Simulation and a small hardware check.

Root read two quoted passages and their surrounding primary text in this session; retained assessment is imported dot analysis, not a fresh full-paper review.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. No contradiction was found in the two sampled passages.

The dot draft reported this broader reading scope: Read v3 text, tables and appendices; figures/code uninspected. HKUST/Shandong developer preprint; no funding declaration located. Simulation and a small hardware check.

## Versions and access

- https://arxiv.org/abs/2608.00569
- https://arxiv.org/html/2608.00569v3
