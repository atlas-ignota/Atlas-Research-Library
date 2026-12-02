---
type: "source"
kind: "paper"
title: "Practical applications of model checking in the Finnish nuclear industry"
author: ["Pakonen, Antti","Tahvonen, Topi","Hartikainen, Markus","Pihlanko, Mikko"]
issued: 2017
publisher: "American Nuclear Society, NPIC and HMIT 2017, vol.2, pp.1342–1352"
link: "https://cris.vtt.fi/en/publications/practical-applications-of-model-checking-in-the-finnish-nuclear-i/"
tier: 2
bib: "page"
accessed: "2026-10-12"
areas: ["Cyber and infrastructure resilience"]
topics: ["Formal verification of industrial and embedded control software","Formal verification effort and specification intent"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Practical applications of model checking in the Finnish nuclear industry

**Provenance.** Primary [VTT repository PDF](https://publications.vtt.fi/julkaisut/muut/2017/OA-Practical_applications_of_model_checking.pdf), read by a parallel reader and checked here in §§3–4 and Table III. Bibliography comes from VTT's institutional record.

**Who is behind it.** VTT, Fennovoima and Fortum project practitioners; SAFIR2018 research funding. Includes paid utility/regulator work and their own assessment of its benefits.

## Facts

- Actual projects covered selected Olkiluoto 3, Loviisa and Hanhikivi I&C logic; “design modifications have been made” to Loviisa RPCS/RTS (§3.2, p.1346). Original account, 2017, not evidence that every design was commissioned. ^f1
- Forty generalized issues are catalogued: “List of generalized design issues” (Table III, p.1348). Timing appears in 42%, spurious actuation 37%, system interactions 17%; categories overlap. Original 2008–2016 project data. ^f2
- Models exclude “the characteristics of the controlled process” (§4, p.1347). Original limitation, 2017; safety relevance can be negligible. ^f3

## Views

- Fortum sees early detection as valuable because later nuclear design changes face approval and commissioning costs (§3.2). Named customer's assessment, not measured savings. ^v1

## Summary

This is sustained industrial use of formal model checking rather than a single academic demonstration. VTT worked for a regulator and utilities on selected digital and FPGA logic, including interactions among protection and actuator-control functions. Its catalog records requirement violations, not verified accidents prevented.

Library reading: the distinction between a logic issue and a plant hazard should be central to technical derisking. The same counterexample may be physically possible, impossible under realistic process dynamics, or possible only after another failure. An operator needs the reachability and consequence analysis before choosing a mitigation.

The process boundary is therefore an opportunity for a next experiment. Start with a checked protection function and model its sensors, actuator delays, reset behavior and surrounding control loops. Then determine whether assumptions that remove counterexamples also remove credible hostile behavior. A normal-operation constraint should not silently exclude input patterns an attacker can create.

This record also shows a procurement route: verification can be an independent design-review service requested by an operator or regulator. Acceptance need not wait for a whole-controller proof, provided the selected scope and residual obligations are explicit.

A stronger adoption record would connect verified design revisions to installed configurations and subsequent changes. Until that link is established, the source supports use in real engineering projects and documented design repairs, while leaving the assurance of the operating plant unresolved.

## Key numbers

- Forty generalized issues, with overlapping 42% timing / 37% spurious-actuation / 17% interaction categories (Table III, p.1348).

## Methods and limits

MODCHK/NuSMV models of vendor function-block diagrams and FPGA logic. Detailed plant context and safety significance are outside the issue catalog.

## Full-text availability

Cover notice: “for personal use only”; other uses require permission. No full text made under the library instruction.
