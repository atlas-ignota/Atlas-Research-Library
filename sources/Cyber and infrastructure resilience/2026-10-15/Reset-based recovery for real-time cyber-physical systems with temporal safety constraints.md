---
type: "source"
kind: "paper"
title: "Reset-based recovery for real-time cyber-physical systems with temporal safety constraints"
author: ["Abad, Fardin Abdi Taghi","Mancuso, Renato","Bak, Stanley","Dantsker, Or","Caccamo, Marco"]
issued: "2016-09"
publisher: "2016 IEEE 21st International Conference on Emerging Technologies and Factory Automation (ETFA)"
link: "http://dx.doi.org/10.1109/ETFA.2016.7733561"
doi: "10.1109/etfa.2016.7733561"
accessed: "2026-10-15"
tier: 2
areas: ["Cyber and infrastructure resilience","AI security and control"]
topics: ["Revoking and stopping AI agent workloads"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Reset-based recovery for real-time cyber-physical systems with temporal safety constraints

## Provenance

Imported from `dot escher 2026-10-15/Reset-Based Recovery - Separate Safety Control and Physical Reset Limits.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

## Who is behind it

UIUC/US Air Force Research Lab control and real-time researchers; AFOSR/NSF-funded, evaluating their design.

## Facts

- Helicopter demonstration used a "dedicated processor" for safety control, remote operator as complex controller, and manual reset triggering (§6.2, PDF p.6). As of 2016-09; original source statement. ^c2imp20261015-82-f1

- Restart invalidates the main-controller PWM, transferring control to the rescue unit, then back afterward. Authors "manually forced" longer booting for evaluation (§6.2, PDF p.6). As of 2016-09; original source statement. ^c2imp20261015-82-f2

## Views

Authors argue recovery can preserve state/time safety constraints (§7). Weight as conditional model-based assurance plus limited physical feasibility, not adversarial recovery validation. ^c2imp20261015-82-v1

## Summary

The physical demonstration uses a separate safety controller and a manually initiated restart of the main controller. It shows a specific way to preserve control during a reset interval. It does not show that the affected processor itself can always enforce its own recovery, or that a restart detects and removes every persistent compromise. The identity and independence of the surviving controller are central to the result.

## Key numbers

- Helicopter demonstration used a "dedicated processor" for safety control, remote operator as complex controller, and manual reset triggering (§6.2, PDF p.6). As of 2016-09; original source statement.

- Restart invalidates the main-controller PWM, transferring control to the rescue unit, then back afterward. Authors "manually forced" longer booting for evaluation (§6.2, PDF p.6). As of 2016-09; original source statement.

## Methods and limits

Flight traces calibrate a model; subsequent safety/performance comparisons are simulated (§§1,6.3). No repeated-flight success denominator. Reachability module assumes fail-stop faults; complex controller permits Byzantine behavior (§5). Safety controller, sensors and switch remain trusted. No demonstrated removal of persistent malicious code.

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above. 

## Versions and access

- https://cs-people.bu.edu/rmancuso/files/papers/reset_based_ETFA16.pdf
