---
type: source
kind: paper
title: "Predictive vision-language monitoring for proactive safety in robot task execution"
author: ["Peña-Narvaez, Juan Diego", "Pérez-Rodríguez, Rodrigo", "Aguado, Esther", "Moreno, Francisco Miguel", "Rico, Francisco Martín"]
issued: 2026-08-03
publisher: "Frontiers in Robotics and AI"
link: "http://dx.doi.org/10.3389/frobt.2026.1870024"
accessed: "2026-10-12"
tier: 2
doi: "10.3389/frobt.2026.1870024"
areas: ["Robotics and autonomous weapons"]
topics: ["Robot recovery skills, rollback and human assistance"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
imported-from: "dot 2026-10-12/Predictive Vision-Language Monitoring - False Alarms Can Break Safe Tasks.md"
license: "https://creativecommons.org/licenses/by/4.0/"
csl-type: journal-article
oa-url: "https://www.frontiersin.org/journals/robotics-and-ai/articles/10.3389/frobt.2026.1870024/pdf"
oa-version: "publishedVersion"
bib-checked: 2026-10-13
---

# Predictive vision-language monitoring for proactive safety in robot task execution

**Provenance.** Imported from the dot draft after two primary-source fact checks on 2026-10-12. Reading scope: Metadata/abstract, framework/monitoring sections and threshold-sensitivity result passage; no complete table/supplement audit.

**Who is behind it.** Rey Juan Carlos University Intelligent Robotics Lab authors evaluate their monitoring system.

## Facts

- Monitor queries use one frame without history, flow or explicit velocity. "single camera frame" (§3.3). As of 2026-08-03. original [Source](https://www.frontiersin.org/journals/robotics-and-ai/articles/10.3389/frobt.2026.1870024/full). ^f1
- A threshold setting causes3/15 safe two-cube trials to fail through replanning confusion; 9/12 successful safe trials also have false-positive replans. "three of 15 safe trials" (§4.5.2). As of 2026-08-03. original [Source](https://www.frontiersin.org/journals/robotics-and-ai/articles/10.3389/frobt.2026.1870024/full). ^f2

## Views

- Authors propose predictive interruption/fallback/replanning to improve simulated task completion. Confidence/weight is limited by the reading scope above. [Source](https://www.frontiersin.org/journals/robotics-and-ai/articles/10.3389/frobt.2026.1870024/full). ^v1

## Summary

**Import synthesis.** The following summary transforms the supplied dot draft and the checked passages; details explicitly attributed to the draft were not independently rechecked in this pass.

The framework couples a VLM planner with an online risk classifier and a plan-level fallback. At each check, the classifier infers near-future violation from a single image plus action and condition text. It lacks explicit temporal observation history. Robot actions are interrupted when an ordinal risk category crosses a chosen threshold, after which the system executes fallback behavior and replans. Tests are simulated rather than deployed industrial operation. The inspected sensitivity passage shows that extra intervention can create task-state confusion and failures in otherwise safe trials. This makes whole-policy evaluation important: classification correctness alone does not capture the consequences of stopping, recovery and revised planning.

The supplied draft additionally reports response latency, threshold-dependent success and timing/replanning averages restricted to successful trials. It warns that clustered frames from a few sequences are not hundreds of independent operating environments. Nominal forecast horizon and available warning after inference are different quantities. It also describes a stress test with more people and changed initialization but no rerun baseline comparison. These extra tables and latency measurements were not fully checked here. A VLM-selected fallback has no general safety proof, and low-level trajectory success does not validate every semantic postcondition.

## Key numbers

- 3/15 safe failures; 9/12 successful safe trials with false replans.

## Methods and limits

- Gazebo comparisons and threshold trials; interrupted/replanned tasks can introduce failures.

## Source check

Checked only the two Facts retained above. Views and Summary retain the draft contributor's synthesis, with unsampled summary details explicitly attributed. Only the two Facts were independently checked against primary text in this pass; the complete original draft is archived. Two original draft facts verified in primary text.
- Dot claimsCC BY; current selected passages do not independently verify notice.

Bibliography and retraction status await the Claude bib pass; identifiers have not been registry-verified by this Codex importer.
