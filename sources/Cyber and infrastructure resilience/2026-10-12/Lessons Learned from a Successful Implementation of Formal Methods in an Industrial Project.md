---
type: "source"
kind: "paper"
title: "Lessons Learned from a Successful Implementation of Formal Methods in an Industrial Project"
author: ["Wassyng, Alan","Lawford, Mark"]
issued: 2003
publisher: "Lecture Notes in Computer Science"
link: "http://dx.doi.org/10.1007/978-3-540-45236-2_9"
doi: "10.1007/978-3-540-45236-2_9"
license: "http://www.springer.com/tdm"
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

# Lessons Learned from a Successful Implementation of Formal Methods in an Industrial Project

**Provenance.** [McMaster's record](https://experts.mcmaster.ca/scholarly-works/133126) supplies bibliography; [author PDF](https://www.cas.mcmaster.ca/~lawford/papers/FME03.pdf) read by a parallel reader, with §§1–2 checked here. Thirteen-year Darlington shutdown-software experience. `bib` was run on 2026-10-12: it verified title, authors, year and DOI, replaced the publisher with the series name "Lecture Notes in Computer Science" (the chapter is FME 2003, LNCS 2805, pp. 133–153), changed the link to its dx.doi.org form and added Springer's text-mining licence URL; the published chapter is not open access. On 2026-10-12 the full-text pass checked f1–f3 and v1 against the PDF (the Springer-typeset chapter as posted by Lawford, 21 pages, printed pp. 133–153); f1 and f3 quotes and locations match; f2's quote matches but its location was corrected from §3 to §2.7 (p.145); v1 is supported (§§2.3, 2.8, 3.2, 4, 6); Key numbers and Methods and limits were extended. Full text: Lessons Learned from a Successful Implementation of Formal Methods in an Industrial Project - Full text.

**Who is behind it.** McMaster researchers who consulted for Ontario Hydro/OPG; firsthand participants whose methods and project are being evaluated.

## Facts

- SDS1 comprised “40,000 lines of code”, including comments: 33,000 FORTRAN and 7,000 assembler, approximately 60 modules, 84 inputs and 27 outputs (§2.1, p.134). Original 2003 retrospective; trip-computer software rather than all plant controls. ^f1
- PVS automated “a subset of all the verification blocks” (§2.7, p.145). Original 2003 account; much verification remained manual. ^f2
- Early verification led regulators to judge the software “safe for use,” with maintainability redesign requested (§2.2, p.134). Authors' 2003 account of earlier regulatory review; independent installation evidence is [[AECB Staff Annual Report for 1999 on the Canadian Nuclear Power Industry]]. ^f3

## Views

- Wassyng and Lawford favor adapting mathematical specification, independent verification and readable notation to industrial work (§§3–6), while calling for better tool and timing support. Experience-based recommendations without a controlled comparator. ^v1

## Summary

The Darlington case applies formal methods across requirements, design and code of nuclear trip computers. Tabular mathematical functions and independent reconstruction of code behavior helped connect implementation to design. Automated theorem proving covered only part of the work.

Library reading: this is a strong precedent for adoption because the methods were embedded in a real safety-software lifecycle and the regulator's separate report confirms installation of the redesigned shutdown software. Those two sources answer different questions: the practitioner paper explains the verification process, while the regulator documents acceptance and operation.

The practical lesson is to budget the whole assurance chain. Domain requirements must be reviewed, timing and hardware interfaces need explicit treatment, and a maintained codebase must remain traceable to the verified design. A powerful prover addresses only some of these tasks. Readable artifacts and team independence can matter as much as automation in making evidence usable.

For a new PLC or relay pilot, the analogous deliverable would be a reviewed protection specification, an implementation-conformance argument and a record linking the accepted artifact to the installed revision. Maintenance should identify changes that require renewed verification.

The scope also limits transfer to cyber defense. Correct trip-computer behavior under its specified interface conditions does not show that an attacker cannot alter those conditions or bypass the shutdown path. That requires a separate threat model and evidence about the surrounding system.

## Key numbers

- Approximately 60 modules, 84 inputs and 27 outputs for SDS1 (§2.1, p.134); code count in Facts.
- 280 access programs in SDS1 (§2.1, p.134); SDD identifiers limited to 6 characters by the FORTRAN 66 compiler (§2.5, p.141).
- About two years to put information hiding into practice through the first design iteration (§3.2, p.149).
- SDS1 code roughly one fifth the lines of code of the Hall and Chapman secure-system project it is compared with (§5, p.151).

## Methods and limits

Tabular specifications, mathematical refinement, independent code-function reconstruction and partial PVS automation. A software assurance case, not a mechanized whole-reactor or cyberattack-resistance proof. Supplementary function tables written by designers were "not considered 'proved'" until verified (§2.5, p.142). The authors say timing requirements were handled worse than logic and that the methods are "too costly without reliable, comprehensive tool support" (§§4, 6, pp.151–152). They report no defect counts or effort figures.
