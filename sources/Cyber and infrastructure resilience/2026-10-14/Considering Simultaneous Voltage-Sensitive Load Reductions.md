---
type: "source"
kind: "report"
title: "Incident Review: Considering Simultaneous Voltage-Sensitive Load Reductions"
author: ["North American Electric Reliability Corporation"]
issued: "2025-01-08"
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/globalassets/our-work/reports/event-reports/incident_review_large_load_loss.pdf"
accessed: "2026-10-14"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Large computational loads, ride-through and grid stability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Incident Review: Considering Simultaneous Voltage-Sensitive Load Reductions

**Provenance.** NERC's original nine-page incident review, found through FERC's July 2026 order; read completely from the helper-converted official PDF. Companion: Considering Simultaneous Voltage-Sensitive Load Reductions - Full text.

**Who is behind it.** NERC Event Analysis, drawing on utility records and discussions with data-center owners. This is an engineering incident review by the reliability organization, not a controlled experiment or a cyber attribution investigation.

## Facts
- On July 10, 2024, a failed lightning arrestor caused a permanent 230 kV line fault; staggered reclosing produced six fault applications in 82 seconds, cleared in 42–66 milliseconds. Quote: "cleared them properly" (p.1). Event as of 2024-07-10; original investigation. ^f1
- About 1,500 MW of data-center demand transferred away through customer controls, rather than utility disconnection. Quote: "exclusively data center-type load" (pp.2–3). Event as of 2024-07-10; original. ^f2
- Most sustained reduction—about 1,260 MW—followed the third voltage depression and lasted hours. Quote: "did not return for hours" (p.8). Event as of 2024-07-10; original. ^f3
- Frequency peaked at 60.047 Hz and recovered in about four minutes; voltage reached 1.07 pu and operators removed capacitor banks. Quote: "60.047 Hz" (p.3). Event as of 2024-07-10; original. ^f4
- A common site control counted three disturbances in one minute before a manual-return transfer. Quote: "three voltage disturbances within one minute" (p.7). As reported 2025-01-08; owner interviews, not universal settings. ^f5

## Views
- NERC recommends dynamic load models, fault-associated load-loss studies, coordination of reclosing with site controls, and agreed reconnection ramps (pp.8–9). It expects the risk to grow with load concentration; no numerical probability is supplied. ^v1

## Summary
One transmission fault can affect many separately controlled sites through a shared voltage disturbance. Sites kept their computing equipment powered through UPS or backup systems while the grid suddenly lost demand. Static UPS, rotary UPS, and disturbance-counting logic produced different recovery patterns. The event did not produce significant grid operating problems, but it exposed a contingency missing from traditional generation-loss planning. Equipment protection and customer continuity can therefore create a grid-wide externality without utility protection malfunction.

## Key numbers
- 1,500 MW total; 1,260 MW sustained third-depression component; 82 seconds; 60.047 Hz (pp.1–3,8; Facts above).

## Methods and limits
- Operator measurements plus site-owner explanations; confidential site identities and fleet-wide prevalence are not provided. The July 2025 LLTF white paper gives a different 60.053-Hz trace; retain the original review's 60.047-Hz value with its source. No malicious action is alleged.
