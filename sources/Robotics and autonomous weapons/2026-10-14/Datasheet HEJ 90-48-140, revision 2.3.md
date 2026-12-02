---
type: source
kind: report
title: "Datasheet HEJ 90-48-140, revision 2.3"
author: ["maxon"]
issued: 2026-06
publisher: "maxon"
link: "https://global.maxongroup.com/hubfs/Datasheet_HEJ_90_48_140_rev2.3.pdf"
accessed: 2026-10-14
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot hardware endurance and serviceability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Datasheet HEJ 90-48-140, revision 2.3

## Provenance

Imported from the dot draft `Maxon HEJ 90 - Duty Cycle and Thermal Limits Matter More Than Peak Torque.md`. codex-1 checked two quoted fact blocks against retrieved source text; the broader reading and analysis below are inherited from the dot and remain unreviewed.

## Who is behind it

Author and publisher are identified above. The dot records this reading scope, affiliation/funding context, and stance: The dot read all datasheet text, especially performance, lifetime and interface tables; mechanical drawings not analyzed. Manufacturer specification, authoritative for advertised limits but not independent endurance testing or deployment evidence.

## Facts

- p.1: 140 Nm peak lasts approximately 4–5 seconds before "temperature protection activates"; 75 Nm nominal assumes free-space mounting and 2 rad/s. (Original-source statement; as published, checked 2026-10-14.) ^f1

- p.3: constant-operation guidance gives 56,000 hours at 30 Nm/10 rad/s versus 14,000 at 60 Nm/5 rad/s; values are a "(simplified) guideline" contingent on environment, lubrication and load cycle. (Original-source statement; as published, checked 2026-10-14.) ^f2

## Views

- Source view and reader assessment — maxon: maxon presents an integrated, robust, efficient joint for modern robotics. Substantial weight for an engineering input specification; lower weight for generalized lifetime or low-cost claims without conditions and test provenance. The source's stated confidence was not separately extracted; confidence judgments in this paragraph are the dot reader's assessment. ^v1

## Summary

The dot's reading covered all datasheet text, especially performance, lifetime and interface tables; mechanical drawings not analyzed. Manufacturer specification, authoritative for advertised limits but not independent endurance testing or deployment evidence.

p.1: 140 Nm peak lasts approximately 4–5 seconds before temperature protection activates; 75 Nm nominal assumes free-space mounting and 2 rad/s.

p.3: constant-operation guidance gives 56,000 hours at 30 Nm/10 rad/s versus 14,000 at 60 Nm/5 rad/s; values are a (simplified) guideline contingent on environment, lubrication and load cycle.

maxon presents an integrated, robust, efficient joint for modern robotics. Substantial weight for an engineering input specification; lower weight for generalized lifetime or low-cost claims without conditions and test provenance.

Peak efficiency is not average efficiency across a task. Cooling, current limits, seals and bearing loads constrain integration. No prices, delivered volumes, yields or lead times establish production scalability.

compare task-specific duty cycles and maintainability before converting actuator specifications into humanoid output forecasts.

Keep simulation, physical demonstrations, sustained operation, and independently validated safety separate. A useful next evaluation would measure complete workflows, intervention requirements, environmental transfer, and consequences of failures alongside successful task completion.

## Key numbers

- p.1: 140 Nm peak lasts approximately 4–5 seconds before "temperature protection activates"; 75 Nm nominal assumes free-space mounting and 2 rad/s. (Facts ^f1)

- p.3: constant-operation guidance gives 56,000 hours at 30 Nm/10 rad/s versus 14,000 at 60 Nm/5 rad/s; values are a "(simplified) guideline" contingent on environment, lubrication and load cycle. (Facts ^f2)

## Methods and limits

Peak efficiency is not average efficiency across a task. Cooling, current limits, seals and bearing loads constrain integration. No prices, delivered volumes, yields or lead times establish production scalability.

Analyst: compare task-specific duty cycles and maintainability before converting actuator specifications into humanoid output forecasts.

This import samples two fact blocks. It does not reproduce the study, audit its underlying data or code, or independently validate all of the dot's analytical judgments.

## Source check

Checked ^f1 and ^f2 on 2026-10-14 against [source edition](https://global.maxongroup.com/hubfs/Datasheet_HEJ_90_48_140_rev2.3.pdf). Quotation case and punctuation were corrected where necessary. Only the two checked fact blocks are retained; other draft fact blocks were not promoted into this note.

