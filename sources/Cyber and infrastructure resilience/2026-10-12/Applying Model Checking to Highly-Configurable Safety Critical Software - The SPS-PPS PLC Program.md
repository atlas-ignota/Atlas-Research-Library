---
type: "source"
kind: "paper"
title: "Applying Model Checking to Highly-Configurable Safety Critical Software: The SPS-PPS PLC Program"
author: ["Fernández Adiego, Borja","Lopez-Miguel, Ignacio D.","Tournier, Jean-Charles","Blanco Viñuela, Enrique","Ladzinski, Tomasz","Havart, Frederic"]
issued: 2022
publisher: "Proceedings of the 18th International Conference on Accelerator and Large Experimental Physics Control Systems"
link: "https://jacow.org/icalepcs2021/doi/JACoW-ICALEPCS2021-WEPV042.html"
doi: "10.18429/JACOW-ICALEPCS2021-WEPV042"
arxiv: "2203.16148"
license: "CC BY 3.0"
tier: 1
bib: verified
accessed: "2026-10-12"
areas: ["Cyber and infrastructure resilience"]
topics: ["Formal verification of industrial and embedded control software","Formal verification effort and specification intent"]
found-by: "codex-1"
written-by: "gpt-6 (Codex); full-text pass by claude-opus-5-5"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Applying Model Checking to Highly-Configurable Safety Critical Software: The SPS-PPS PLC Program

**Provenance.** Read the [five-page proceedings paper](https://proceedings.jacow.org/icalepcs2021/papers/wepv042.pdf), pp.759–763. [Publisher record](https://proceedings.jacow.org/icalepcs2021/doi/JACoW-ICALEPCS2021-WEPV042.html) identifies the work. Conference 2021, proceedings copyright 2022 and March 2022 arXiv deposit are versions of one work. `bib` was run on 2026-10-12 on the DOI: it verified title, authors, year and no retraction, replaced the publisher "JACoW, ICALEPCS2021 proceedings" with the proceedings title, changed the link to the jacow.org DOI landing page and upper-cased the DOI prefix (DOIs are case-insensitive); it printed no licence, so the page notice's CC BY 3.0 stays. Bib lists the authors alphabetically after the first; the byline order (Fernández, Lopez-Miguel, Tournier, Blanco, Ladzinski, Havart) is kept. On 2026-10-12 the full-text pass checked f1–f3 and v1 against the PDF; f1's "16 access zones" is in §SPS Personnel Protection System, not the introduction, so its location was corrected; other quotations and locations matched; Key numbers were extended. Full text: Applying Model Checking to Highly-Configurable Safety Critical Software - The SPS-PPS PLC Program - Full text.

**Who is behind it.** CERN control and protection engineers evaluating their own personnel-protection program and PLCverif.

## Facts

- The design document has “106 formulas” for 29 FC/FB modules; the architecture serves 16 access zones (§Software Modules Specification, p.760; §SPS Personnel Protection System, p.759). Original project description, 2022. ^f1
- An access-key release check found a PLC bug in “147 seconds”; the missing variables were added before commissioning (§Example 3, p.763). Original result, 2022. ^f2
- Authors validated “a few critical functions,” while larger functions hit state-space limits (§Analysis, p.763). Original scope report, 2022; not all 29 modules were proved. ^f3

## Views

- Fernández Adiego and colleagues favor integrating model checking into PLC development tools and improving abstraction/performance (§Conclusions, p.763); recommendations based on this project's remaining manual work. ^v1

## Summary

The project applies checking to configurable Siemens safety-PLC modules for SPS personnel access and beam protection. It demonstrates useful repairs before commissioning, while making its limited coverage explicit. A result on a module should not be counted as verification of the distributed protection system.

The system has three PLC layers (one Global Interlock PLC, 16 Site PLCs and 16 Access Point PLCs), and all Site PLCs run one generic program with per-zone configuration. Requirements were written as pseudo-formal if-else Boolean formulas, hand-translated into PLCverif assertions. Of the functions checked, two are reported: SIF-X1's safety-chain status requirement held in all 16 per-chain cases, while SIF-2's mode-transition and key-release logic produced counterexamples traced once to a missing variable in the specification and once to a program bug.

Library reading: configuration is a promising target because a reusable function can be deployed with many parameter combinations. An assurance claim should state whether it covers every allowed configuration, one installed configuration, or only the inputs represented in a particular check. These scopes imply different maintenance obligations.

The distinction between incomplete requirements and code bugs also matters for acceptance. A counterexample is a starting point for domain review; it can expose an unsafe implementation, a missing condition in the desired behavior, or an unrealistic environmental assumption. The record of that review should explain which changed and why.

A future critical-infrastructure pilot could select one access or interlock function, enumerate its legitimate override modes and prove its protection action under a named input-fault model. An independent exercise would then test the interfaces that can bypass or disable it. That combination would create evidence about a useful protection boundary.

The paper's compute times support repeated checking of small modules. They do not show that the remaining system scales similarly or that all composition obligations have been discharged. Success criteria should include coverage and unresolved checks alongside elapsed runtime.

## Key numbers

- 106 formulas / 29 modules; 16 access zones; 147-second failing check (Facts, pp.759–763).
- Site PLC logic runs from a cyclic interrupt every 300 ms (§Software Architecture, p.760).
- SIF-X1: 16 verification cases, all satisfied, in 41 seconds; about 2^1846 ≈ 5.0·10^555 input/configuration combinations; about 700 STL lines (§SIF-X1 Function, p.762).
- SIF-2: about 2^305 ≈ 6.5·10^91 combinations; about 1200 STL lines; the specification-gap counterexample took 93 seconds (§SIF-2 Function, p.762).

## Methods and limits

TIA Portal FBD export, XML-to-STL translation, PLCverif and model-checker backends. Manual requirement formalization and state-space limits remain. No adversarial network assessment or commissioning certificate supplied.
