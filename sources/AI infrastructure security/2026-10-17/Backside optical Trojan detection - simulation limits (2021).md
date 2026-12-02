---
type: source
kind: paper
title: "Hardware Trojan Detection Using Backside Optical Imaging"
author: ["Zhou, Boyou", "Aksoylar, Aydan", "Vigil, Kyle", "Adato, Ronen", "Tan, Jian", "Goldberg, Bennett", "Ünlü, M. Selim", "Joshi, Ajay"]
issued: 2021-01
publisher: "IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems"
link: "https://doi.org/10.1109/TCAD.2020.2991680"
doi: "10.1109/tcad.2020.2991680"
accessed: 2026-10-17
license: "https://ieeexplore.ieee.org/Xplorehelp/downloads/license-information/IEEE.html"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Hardware attacks on model custody and confidential computing"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Hardware Trojan Detection Using Backside Optical Imaging

**Provenance.** Read methods, conclusion and limitations in [author-hosted accepted article](https://people.bu.edu/joshi/files/Zhou2020Tcad.pdf); bib verified. Byline supplies Ünlü's diacritic.

**Who is behind it.** Boston University imaging/design researchers; BU and NSF support, grant ECCS-1641018 (acknowledgment).

## Facts
- Authors state "we have only focused on simulation based detection" (§VIII). As of the article; original disclosure, not measured fabricated-chip detection. ^f1
- Conclusion reports simulated detection "less than 0.1%" total chip area using near-infrared backside imaging and modified reflective fill cells (§IX). As of 2020 accepted edition/2021 issue; original simulation. ^f2
- Dopant and transistor-dimension changes are among changes "our method cannot detect" (§VIII). Original stated limitation. ^f3

## Views
- Authors propose nondestructive optical comparison with a design-derived reference and leave measured test-chip results to future publication. ^v1

## Summary
FDTD models generate cell reflections and golden images; simulated deviations and noise test comparison algorithms. The figures are not a physical incoming-inspection evaluation.

## Key numbers
- Below 0.1% area: conclusion; not an empirical detection floor.

## Methods and limits
- No measured operational recall, FPR or AI-server scope.
- Footer states "republication/redistribution requires IEEE permission"; no full text made.
