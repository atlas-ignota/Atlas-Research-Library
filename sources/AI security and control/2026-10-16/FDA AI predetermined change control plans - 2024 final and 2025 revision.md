---
type: "source"
kind: "report"
title: "Marketing Submission Recommendations for a Predetermined Change Control Plan for Artificial Intelligence-Enabled Device Software Functions"
author: ["Food and Drug Administration"]
issued: "2025-08-18"
publisher: "Food and Drug Administration"
link: "https://www.fda.gov/regulatory-information/search-fda-guidance-documents/marketing-submission-recommendations-predetermined-change-control-plan-artificial-intelligence"
report-number: "GUI00020049; FDA-2022-D-2628"
accessed: "2026-10-16"
tier: 1
areas: ["AI security and control"]
topics: ["Regulatory change control for safety-critical systems"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Marketing Submission Recommendations for a Predetermined Change Control Plan for Artificial Intelligence-Enabled Device Software Functions

**Provenance.** One work covering the 4 December 2024 final guidance and 18 August 2025 revision. Read the current FDA PDF's policy/method sections and §V.D in the original [HHS-retained 2024 edition](https://www.hhs.gov/guidance/sites/default/files/hhs-guidance-documents/FDA/Guidance-Predetermined-Change-Control-AIML.pdf). Current PDF is [FDA media 166704](https://www.fda.gov/media/166704/download). A complete textual revision comparison was not performed. FDA AI predetermined change control plans - 2024 final and 2025 revision - Full text

**Who is behind it.** FDA CDRH, CBER, CDER and Office of Combination Products. Nonbinding submission recommendations implementing section 515C; the legal exception and each device's actual clearance are separate evidence. The title page itself records both issuance dates.

## Facts

- Plans contain a Description of Modifications, Modification Protocol and Impact Assessment (§V.A, pp.10–11, current). The authorization must come through a marketing submission; a Pre-Submission discussion does not authorize a plan (§V.B, pp.11–13). Quote: “A PCCP should consist” (§V.A, p.11). As of 2025 revision; original guidance. ^f1
- If a modification is described in the authorized plan and implemented according to its protocol, “a new marketing submission is not necessary” (§V.D, p.16, both editions). As of 2024/2025; original control logic, not a blanket waiver for all updates. ^f2
- Plans should contain “a limited number of modifications” that are specific and verifiable/validatable (§VI, p.20, current). Automatic deployment and local adaptation are contemplated within specified bounds (§VI.B, pp.21–22). As of 2025; original guidance. ^f3
- For an unresolvable performance-evaluation failure, the affected modifications “will not be implemented” (§VII.B.3, p.27, current). The failure is recorded; protocols specify sequestered test data, metrics and statistical plans. As of 2025; original recommendations. ^f4

## Views

- FDA recommends planned validation, independent test data, comparisons to original and last-modified versions, user communication, monitoring and rollback considerations (§VII, pp.25–29; Appendix A, pp.35–37). Its stated goal is iterative improvement with continued reasonable assurance of safety/effectiveness, not autonomous learning unconstrained by authorization. ^v1

## Summary

The plan is reviewed in advance as part of an FDA marketing authorization. It describes a bounded set of proposed modifications, how they will be developed and evaluated, and their anticipated effects on the device. Once authorized, a manufacturer can implement a consistent change through the authorized protocol without a separate marketing submission for each iteration. Both content and process matter: being the right kind of change is insufficient if implementation departs from the protocol. An out-of-plan change returns to the ordinary modification screen; a plan amendment can itself require review.

The guidance contemplates automatically deployed changes and local adaptation, while asking for a limited, specific modification scope. Its performance-evaluation recommendations include protected testing data, acceptance criteria and statistical analysis, version comparisons and a prohibition on implementing a modification after an unresolvable failure. Communication, monitoring and recovery considerations accompany the technical tests. This is prospective control design. It supplies no denominator for inspections, realized postimplementation audit frequency or evidence that approved plans have always been followed. The HeartFocus clearance note supplies one actual authorization, separately from these general recommendations.

## Key numbers

Originally issued 4 December 2024; revised 18 August 2025; three plan components (§V.A). These are provenance/structure counts, not performance measures.

## Methods and limits

Both primary editions checked for the central authorization logic; no claim that every passage is unchanged. The 2025 full text is stored. Earlier QS references flag the 2026 QMSR transition. No achieved audit rate or outcome study in this document.
