---
type: source
kind: webpage
title: "Real-Time Integrity Protection of AI-Driven Scientific Workflows"
author: ["Thomas Jefferson National Accelerator Facility"]
publisher: "Jefferson Lab"
link: "https://www.jlab.org/real-time-integrity-protection-ai-driven-scientific-workflows"
accessed: 2026-10-14
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI-operated laboratories and scientific infrastructure","Backdoor scanning and poisoning forensics"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Real-Time Integrity Protection of AI-Driven Scientific Workflows

**Provenance.** Jefferson Lab's project abstract found by searching the exact ODU title on DOE's selection roster. Read the whole abstract and the linking [2026 Phase I grants page](https://www.jlab.org/AI/genesis/RFAPhaseIgrants). The abstract's subtitle is Physics-Aware Guardrails for Real-Time Integrity Protection of AI-Driven Scientific Workflows. No publication date is displayed.

**Who is behind it.** DOE's Jefferson Lab describes a joint project led by Old Dominion University. DOE's separate July roster names Jiang Li as PI. The laboratory is a participating implementation/test institution and benefits from the award; the abstract announces intended work, not independently measured performance.

## Facts

- The abstract describes a "nine-month feasibility study" led by ODU with Jefferson Lab (opening paragraph). Accessed October 14, 2026; original project description. ^f1
- Task 1 specifies an ingestion-attack target of "AUC) greater than 0.90" (final paragraph, Task 1). Accessed October 14, 2026; original proposed metric, not a result or a backdoor-detector score. ^f2
- Task 2 addresses "supply chain backdoors" using Semantic Attention Divergence and entropy monitoring, with legitimate beam trips as a natural-trigger control (final paragraph, Task 2). Accessed October 14, 2026; original proposed method. ^f3
- Task 3 aims to "correct at least 80% of flagged samples" to physically valid states (final paragraph, Task 3). Accessed October 14, 2026; original recovery target, conditional on being flagged, not all attacks. ^f4

## Views

- Jefferson Lab proposes that physics-informed guards can separate unusual real phenomena from interference while sustaining scientific operations. Its rationale is to combine ingestion monitoring, backdoor discrimination and post-inference physical validation. No confidence interval or completed comparative evaluation is supplied. ^v1

## Summary

This is the clearest public project-level milestone specification found in the award search. The ODU-led feasibility study protects two concrete Jefferson Lab workflows: a Hydra detector-data quality pipeline using convolutional networks, and an EPICS radiation-monitoring pipeline using multitask Transformers. These are scientific monitoring models, not a disclosed frontier LLM deployment.

The proposed framework has three distinct endpoints. First, a physics-aware intrusion detector based on variational autoencoders should detect ingestion attacks with AUC exceeding 0.90. Second, attention-divergence and entropy signals should distinguish planted supply-chain backdoors from natural triggers such as legitimate beam trips. Third, an energy-based model constrained by physics should repair at least eighty percent of samples already flagged. Only the first and third tasks have numerical goals on the page. Their denominators differ, and neither is the backdoor detector's sensitivity at a specified false-positive rate.

This establishes a named mitigation builder, an actual DOE facility environment and goals whose delivery can be checked publicly. A follow-up report could compare achieved ingestion AUC with the stated target and report the fraction of flagged outputs restored. However, recovery to a physically valid state does not itself show correct scientific conclusions or elimination of the attacker's objective. Likewise, classifying known backdoor triggers is weaker than discovering a previously unknown dormant backdoor.

A strong public result would disclose held-out/adaptive attacks, sample sizes, uncertainty, benign rare-event false alarms, detection and recovery latency, and residual scientific harm. No such achieved result is reported here. The project also does not specify malicious allegiance, reward poisoning, preference tuning or a post-training LLM audit.

## Key numbers

- Nine months: planned feasibility-study duration (f1).
- AUC >0.90: Task 1 ingestion-attack target (f2).
- At least 80%: Task 3 recovery target among flagged samples (f4).
- Two named workflows; no quantitative Task 2 backdoor target or awarded dollar amount.

## Methods and limits

Short project abstract. No benchmark dataset, split, threat budget, AUC variant, confidence interval, latency or achieved score is given. The separate DOE roster establishes selection; the lab lists this under Phase I grants, but no signed agreement or exact obligation is published in the read pages. Preserve goals as goals.
