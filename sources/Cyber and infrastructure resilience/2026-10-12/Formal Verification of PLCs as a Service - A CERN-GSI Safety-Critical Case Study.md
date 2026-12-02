---
type: "source"
kind: "paper"
title: "Formal Verification of PLCs as a Service: A CERN-GSI Safety-Critical Case Study"
author: ["Lopez-Miguel, Ignacio D.","Fernández Adiego, Borja","Salinas, Matias","Betz, Christine"]
issued: 2025
publisher: "Lecture Notes in Computer Science"
link: "http://dx.doi.org/10.1007/978-3-031-93706-4_13"
doi: "10.1007/978-3-031-93706-4_13"
arxiv: "2502.19150"
license: "CC BY 4.0 (extended arXiv version)"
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

# Formal Verification of PLCs as a Service: A CERN-GSI Safety-Critical Case Study

**Provenance.** Read the [23-page extended preprint](https://arxiv.org/pdf/2502.19150), §§2–4 and Appendices A–B. [TU Wien's record](https://repositum.tuwien.at/handle/20.500.12708/218546) identifies the NFM edition, pp.227–235. These are versions of one work; appendix examples also include other CERN projects. `bib` was run on 2026-10-12 on the DOI and the arXiv ID: it verified title, year and DOI, replaced the publisher "Springer, NASA Formal Methods 2025" with the series "Lecture Notes in Computer Science" and changed the link to its dx.doi.org form, and found no retraction. Bib lists the second author as "Adiego, Borja Fernández", but the byline gives the compound surname Fernández Adiego (as bib's own JACoW record for the SPS-PPS paper does), so "Fernández Adiego, Borja" is kept. Bib's licence for the chapter was only Springer's text-mining URL, so the arXiv extended version's stated CC BY 4.0 is kept. On 2026-10-12 the full-text pass checked f1–f4 and v1 against the PDF; all quotations and locations matched and none needed correction; Key numbers and Methods and limits were extended from the appendix. Full text: Formal Verification of PLCs as a Service - A CERN-GSI Safety-Critical Case Study - Full text.

**Who is behind it.** TU Wien, CERN and GSI engineers evaluating their collaboration; EU Horizon 2020 grant 101034440 and WWTF ICT22-023 supported it. Their implementation experience is direct; benefits are self-assessed.

## Facts

- CERN checked FAIR's personnel-access PLC project; the revised program was “fully aligned with the formal requirements” (§3, p.6). Original project report, 2025; no commissioning date given. ^f1
- Models of proprietary functions were validated against “all the simulated scenarios” (§2.3, p.6). Original method, 2025; this is not an exhaustive equivalence proof against vendor binaries. ^f2
- “Incomplete requirements” are the most common discrepancy category in the cross-project appendix (B, p.19). Original qualitative experience, 2025; no numerical bug census. ^f3
- The three-team collaboration added models of “FDBACK, CTUD, ESTOP1, and FDB_TIME” (§3, p.6). Original tool-development report, 2025. ^f4

## Views

- Lopez-Miguel and colleagues advocate independent requirements, implementation and verification teams with iterative repairs (§2.1); an engineering recommendation without quantified comparative cost evidence. ^v1

## Summary

The paper shows a real organizational route to checking an entire safety-critical PLC project. Verification corrected mismatches and expanded PLCverif's models of proprietary Siemens functions. The extended version makes the specification and black-box modeling problems especially visible.

The method for a know-how-protected function runs from documentation analysis through PLCSIM simulation, a hand-built timing diagram, spreadsheet-generated input assignments and assertions, and a hand-written PLC-code model, which PLCverif then checks against those assertions until no discrepancy remains (§2.3; Appendix A). Appendix B sorts discrepancies found across CERN projects into incomplete requirements, program bugs and minor documentation errors, with worked examples on priorities, incomplete state machines, shared inter-module variables and timers.

Library reading: this is a useful candidate pattern for an external assurance service. Independence should mean that an engineer who understands the facility owns the intended protection behavior, while another team checks the implementation. A passing result becomes useful to an operator when its program revision, property set, translation path, function-library versions and timing assumptions are recorded together. That evidence package would let a maintainer determine whether a later edit still falls inside the checked boundary.

A model learned from selected simulator traces also needs a separate acceptance argument. Additional traces may improve confidence, but an untested behavior can still invalidate the model. The decisive question is whether the assumed function behavior is conservative for the protection property, or independently justified by the vendor.

For cyber resilience, the next step would be to formulate properties under hostile inputs and compromised neighboring components. Requirements matching alone does not establish that radiation access remains safe when an attacker can change the program, inputs, configuration or execution environment. The source does not supply that broader result.

## Key numbers

- Three independent teams; four added proprietary-function models (§3, p.6): FDBACK, CTUD, ESTOP1 and FDB_TIME.
- The original FDBACK model is "about 100 lines of code" (§2.3, p.6; A.4, p.15).
- Modeling the original FDBACK used "six spreadsheets with 25 cycles each" (A.3, p.14).
- Model check set-up for the simplified FDBACK: fixed PLC cycle of 100 ms and CBMC loop unwinding of 6 (A.5, p.17).

## Methods and limits

PLCverif plus simulator-informed function models; time is handled by fixing the PLC cycle length and bounding loop unwinding to the timing-diagram length (A.5), so model acceptance covers only the simulated scenarios. No measured effort, complete vendor-binary equivalence, plant proof or field security assessment is reported.
