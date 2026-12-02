---
type: "source"
kind: "report"
title: "Guidance for Evaluation of Defense in Depth and Diversity to Address Common-Cause Failure Due to Latent Design Defects in Digital Instrumentation and Control Systems"
author: ["U.S. Nuclear Regulatory Commission"]
issued: 2024
publisher: "U.S. Nuclear Regulatory Commission"
link: "https://www.nrc.gov/docs/ML2400/ML24005A077.pdf"
report-number: "NUREG-0800; Branch Technical Position 7-19, Revision 9"
accessed: "2026-10-15"
tier: 1
areas: ["AI security and control"]
topics: ["Diverse AI monitors and common-cause failure"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Digital I&C diversity review — BTP 7-19 Revision 9

## Provenance
Read May 2024 Revision 9, especially background and acceptance criteria B.1.1/B.3.1.1–2. Delegated reader verified it is the version currently listed in NRC's [Chapter 7 index](https://www.nrc.gov/regulations-legislation/nureg-series-publications/publications-prepared-by-nrc-staff/nureg-0800/chapter-7), checked 2026-10-15. Found by BTP-number search. Digital I and C diversity review - NRC BTP 7-19 Revision 9 - Full text

## Who is behind it
NRC staff's Standard Review Plan for nuclear-power-plant applications. Authoritative review criteria within its scope, but its front matter explicitly distinguishes the SRP from regulations and permits acceptable alternative compliance methods. It is a regulator's acceptance framework, not measured proof of reliability.

## Facts
- Revision 9 states “diversity needs to be paired with independence” (B.3.1.1, p.19). Credited portions must independently achieve the safety function, avoid common components/resources/tools that can defeat them, work under associated event conditions, and receive periodic surveillance (pp.19–20). As of May 2024; original review criteria. ^f1
- If a CCF “is risk significant”, criteria require diverse means if other prevention/mitigation techniques have not been adequately justified (B.1.1, p.10). The objective allows a CCF to be prevented, mitigated or shown not risk significant. As of May 2024; original criteria, not a universal dissimilar-hardware requirement. ^f2
- NRC cautions that the CR-7007 diversity-scoring method “has not been benchmarked” and should not be the sole adequacy basis (background, p.7). Original guidance as of May 2024, not independent testing of the scoring method. ^f3
- Testing credit depends on a design simple enough for exhaustive testing of relevant combinations/sequences, logic and states (B.3.1.2, pp.20–21); the section asks whether “all latent design defects have been identified and corrected”. Original review criteria as of May 2024, not a claim that ordinary benchmark coverage suffices. ^f4

## Views
- NRC favors case-specific justification that the credited defense can survive the same CCF and perform its plant safety function. General development quality and an unvalidated diversity score cannot alone discharge this burden (background; B.3). Confidence is expressed as review acceptance conditions, without a general software beta factor. ^v1

## Summary
This revision addresses latent design defects that can cause loss of function, spurious operation or new initiating events. Its unit of evaluation is plant response to a postulated common-cause failure, rather than simply the nominal reliability of a digital component. Risk-informed alternatives are explicitly allowed.

Where diversity is credited within the system, each diverse portion must perform the safety function independently. Reviewers examine common power, memory, buses, communications, engineering and maintenance tools, as well as shared latent defects. Continued availability is supported by event-condition reliability and surveillance. These criteria separate diversity of implementation from containment of fault propagation and from maintaining the backup over time.

For AI monitoring the analogy is structural: a useful diverse model still needs an observation path, decision path and intervention mechanism that the same initiating fault cannot defeat. This is a library inference, not NRC guidance for AI. Neither source code difference nor separate model vendors supplies a measured probability of joint escape. The document offers no empirical reliability multiplier that can be transferred to AI monitors.

## Key numbers
- Revision 9, May 2024; current listing checked 2026-10-15. Five criteria (a–e) for credited internal diversity, pp.19–20. No measured error rate.

## Methods and limits
- Acceptance framework tied to NRC regulations and plant safety analysis, not a field experiment. Risk significance and claimed design simplicity need their own substantiation.
