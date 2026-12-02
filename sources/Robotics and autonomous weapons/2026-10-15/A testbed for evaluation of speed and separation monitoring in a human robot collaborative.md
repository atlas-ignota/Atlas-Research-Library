---
type: "source"
kind: "report"
title: "A testbed for evaluation of speed and separation monitoring in a human robot collaborative environment"
author: ["Szabo, Sandor","Shackleford, William","Norcross, Richard","Marvel, Jeremy"]
issued: 2012
publisher: "National Institute of Standards and Technology"
link: "http://dx.doi.org/10.6028/NIST.IR.7851"
doi: "10.6028/nist.ir.7851"
report-number: "NISTIR 7851"
accessed: "2026-10-15"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Humanoid robot functional safety and certification"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# A testbed for evaluation of speed and separation monitoring in a human robot collaborative environment

**Provenance.** Imported from dot draft; codex-2 checked two primary-source fact blocks on 2026-10-15. 

**Who is behind it.** NIST Intelligent Systems Division

## Facts

- Testbed system had not undergone safety qualification and was not suitable for real-world application. Source text: "has not undergone safety qualification" (§1, printed pp.1–2). source edition 2012; original documented statement; checked 2026-10-15. ^c2i-20261015-157-f1
- At 2.0m/s, dynamic SSM did not fully stop the robot before the defined contact threshold; 1.0m/s example stopped earlier. Source text: "not fully stopped" (§9, printed pp.14–15, narrative introducing Figures 12–13). source edition 2012; original documented statement; checked 2026-10-15. ^c2i-20261015-157-f2

## Views

Authors position the testbed as evidence for validation methods. Its independent observation reveals why a plausible monitoring algorithm and sensing components do not establish an effective safety function. ^c2i-20261015-157-v1

## Summary

A rolling mannequin lacks walking dynamics. Independent camera tracking itself had coverage gaps, possible identity swaps and reported maximum error of 5.3cm. Ground truth also needs qualification.

Experiment inferred when the stop command should occur; it did not log that instant. Reaction estimates rely on model assumptions, including constant acceleration. Confidence intervals on fitted parameters should not be interpreted as guarantees for individual stops.

Occlusion detection without controller integration leaves the hazard-response chain incomplete.

## Key numbers

- At 2.0m/s, dynamic SSM did not fully stop the robot before the defined contact threshold; 1.0m/s example stopped earlier. (§9, printed pp.14–15, narrative introducing Figures 12–13).

## Methods and limits

Dot reading record: Read text/tables/appendices; plots uninspected, equations not rederived. NIST standards-development prototype. Historical evidence, not present-day product guidance.

Read draft and targeted primary-source passages around two quoted facts; no code execution, figure inspection or independent replication. Searched all sources and vault 10 sources by title, canonical URL and identifiers; no duplicate found. No matching inbox-done filename found.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. No contradiction was found in the two sampled passages.

The dot draft reported this broader reading scope: Read text/tables/appendices; plots uninspected, equations not rederived. NIST standards-development prototype. Historical evidence, not present-day product guidance.

## Versions and access

- https://nvlpubs.nist.gov/nistpubs/ir/2012/NIST.IR.7851.pdf

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed)

Imported from `dot 2026-10-15/NIST SSM Testbed - Independent Measurement Exposes a Missed Stop Boundary.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

### Facts checked in this import

- The system “has not undergone safety qualification” (§1, p1) and is unsuitable for real-world application. As of 2012; original source statement. ^c2imp20261015-125-f1

- At 2m/s, the robot was “not fully stopped” before the defined contact threshold (§9, p15); lower-speed examples stopped earlier. This is a boundary violation, not documented human injury. As of 2012; original source statement. ^c2imp20261015-125-f2

### Source check

Primary passage checks completed for the two Facts below. 

### Versions and access

- https://nvlpubs.nist.gov/nistpubs/ir/2012/NIST.IR.7851.pdf
