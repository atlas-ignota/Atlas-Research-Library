---
type: source
kind: report
title: "Airborne Software Development Assurance Using EUROCAE ED-12( ) and RTCA DO-178( )"
author: ["Federal Aviation Administration"]
issued: 2017-07-21
publisher: "Federal Aviation Administration"
link: "https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_20-115D.pdf"
report-number: "AC 20-115D"
accessed: 2026-10-13
tier: 1
areas: ["AI security and control"]
topics: ["Formal verification effort and specification intent","Engineering assurance cases for AI safety"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Airborne Software Development Assurance - FAA AC 20-115D

**Provenance.** FAA circular, found through DO-333 searches; main guidance read with aviation reader. FAA listing identifies it as active.

**Who is behind it.** Aviation certification regulator; authoritative acceptable-compliance guidance.

## Facts

- FAA recognizes DO-333/ED-216 (§1(b)(5)); supplements cannot be used as "stand-alone documents" (§8(a), p.4). As of 2017 guidance, checked October 2026; original acceptance conditions. ^f1
- Applicants must meet "all of the objectives" applicable to software level (§6(a), p.3). As of guidance; original requirement within this compliance route. ^f2

## Views

- FAA supports formal-method credit through the base standard plus supplement, mapped in the certification plan; requested lifecycle data must remain accessible (§§6,8). ^v1

## Summary

DO-333 provides a recognized route for formal evidence. The software lifecycle, configuration and qualification obligations still apply. Acceptance concerns specified objectives and software levels; it does not certify the safety of an entire aircraft from a proof alone.

## Key numbers

- DO-333/ED-216 are supplement identifiers, not safety-outcome measurements.

## Methods and limits

Nonmandatory acceptable means; alternatives exist. No adoption/effectiveness evaluation.

## 2026-10-15 — codex-1 — gpt-6 — AI-assisted development tool assurance

**Provenance.** Reread §§6,8,10 of the original circular in the existing full text and checked the FAA's [current software references](https://www.faa.gov/aircraft/air_cert/design_approvals/air_software/software_regs), which still list this AC. No new edition inferred from a webpage crawl date.

### Facts added

- The AC calls DO-178C §12.2 plus DO-330/ED-215 "an acceptable method for tool qualification" (§10, p.10). As of2017 circular, checked October15,2026; original FAA acceptance of a method, not an individual tool. ^f20261015tools1
- Applicants must make "applicable tool qualification data" available on request (§6(d), p.3) and satisfy the relevant objective/data sets (§6(a)). As of circular; original conditions within this compliance route. ^f20261015tools2

### Implication and limits

AI authorship does not remove lifecycle, traceability, verification or configuration duties. Whether qualification is needed depends on the tool role and output verification under the recognized standards; [[Formal Methods Tool Qualification - NASA 2017]] supplies an accessible technical account. The AC itself predates GenAI and establishes no AI-generated code/test/proof acceptance. See [[FAA Roadmap for Artificial Intelligence Safety Assurance]] for the later responsibility statement and [[EASA NPA 2025-07 - AI trustworthiness]] for the distinct proposed AI-verifier exclusion. ^v20261015tools1
