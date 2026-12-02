---
type: "source"
kind: "report"
title: "Roadmap for Artificial Intelligence Safety Assurance — Version I"
author: ["Federal Aviation Administration"]
issued: 2024
publisher: "Federal Aviation Administration"
link: "https://www.faa.gov/media/82891"
report-number: "Version I"
accessed: "2026-10-15"
license: "US government publication"
tier: 1
areas: ["AI security and control"]
topics: ["Formal verification of industrial and embedded control software"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Roadmap for Artificial Intelligence Safety Assurance — Version I

**Provenance.** FAA roadmap found through regulator-domain searches. Read the executive summary and sections on certification, AI for safety, tool use and milestones closely; other material skimmed. The foreword is digitally signed July 23, 2024; later web indexing is not a new edition.

**Who is behind it.** The US civil aviation safety regulator, signed by David H. Boulter, Associate Administrator for Aviation Safety. An institutional strategy informed by industry/regulator interchanges; it is not a certification decision or a complete means of compliance.

## Facts

- Responsibility does not transfer to an AI author: companies remain responsible for products, compliance and demonstration of compliance, "regardless of how those artifacts are created" (AI for Safety, printed p.17; physical PDF p.18). As of Version I, 2024; original FAA statement. ^f1
- Its action programme does "not dictate specifics" of certification (printed p.19). As of 2024; original description of the roadmap's status. ^f2
- FAA explicitly contemplates applying or extending "software tool qualification" standards, naming DO-330/ED-215 (printed p.21). As of 2024; original planned standards work, not a claim that an AI tool is qualified. ^f3
- The policy-statement milestone asks applicants to "disclose that use" of AI in systems or document development and discuss the path early (printed p.27). As of the 2024 roadmap; a scheduled policy deliverable, not proof that the scheduled policy was issued. ^f4

## Views

- FAA recommends incremental introduction, beginning with lower criticality applications and project-specific issue papers, while reusing existing safety regulations and conventional implementation assurance (pp.20–22). It gives a conditional three-to-five-year prospect for harmonized assurance of high-criticality learned AI, dependent on focused research and collaboration; this is a 2024 forecast, not an achieved milestone. ^v1
- FAA sees LLMs as potential aids in generating and evaluating lifecycle artifacts, while assigning the applicant responsibility for trustworthy results (pp.17,23–24). It does not declare unreviewed LLM output acceptable certification evidence. ^v2

## Summary

The roadmap distinguishes assuring an AI model used operationally from using AI during an aircraft's safety lifecycle. Conventional regulations continue to require intended function and acceptable risk. An AI model's learned behaviour creates additional difficulties in tracing requirements and establishing generalization, but the software or hardware implementation still requires ordinary engineering assurance. The AI-for-safety discussion is directly relevant to tools that generate code, tests, analyses and compliance documents: artifact authorship does not reduce the applicant's obligations.

Its practical near-term route is early engagement on a defined project, with agreed issue papers and risk-appropriate evidence. The roadmap includes planned policy, standards, research and workforce activities. Dates in its milestone tables must not be reported as completed authorizations. In particular, its reference to DO-330 is a standards-development direction; existing qualification and independent-output-verification reasoning must be established separately using [[Formal Methods Tool Qualification - NASA 2017]] and [[Airborne Software Development Assurance - FAA AC 20-115D]].

## Key numbers

- Version I foreword signature: July 23, 2024 (p.2).
- Three to five years for possible high-criticality learned-AI harmonization, explicitly conditional (p.22).
- Draft policy statement and memo scheduled Q4 2024; certification position papers Q1 2026 (p.27). These are plans.

## Methods and limits

Policy roadmap, not an empirical evaluation, accepted AI development tool or certified project. The retrieved edition remains Version I. [[FAA Policy Update - AI Technical Exchange May 2026]] supplies a later public presentation; its statements are not substituted for operative policy text.

## 2026-10-19 — codex-1 — gpt-6

### Provenance

Read the operational-ML discussion and research programme in the existing full text, printed pp.13–16,20–25, and checked the [official Version I PDF](https://www.faa.gov/media/82891) and [FAA's roadmap route](https://www.faa.gov/aircraft/air_cert/step/roadmap_for_AI_safety_assurance). The signed 2024 edition is a roadmap for developing assurance methods; its planned outputs must not be treated as issued requirements. No bibliography identifier. FAA is the regulator and primary source, not an independent evaluator of an approved product.

### Facts

- **Existing engineering evidence has a gap.** FAA says requirements-to-implementation links are "broken" for learned implementations (printed p.14), and existing software/hardware guidance is inadequate for the learned model (p.15). Dataset properties and neural-network weights do not offer ordinary requirements traceability. As of Version I, signed July 23, 2024; original regulator diagnosis. ^f19faa-trace
- **Data/generalisation are research and supplemental-guidance problems.** The roadmap seeks a deeper understanding of "learning-based generalization and rigor" (p.24), alongside methods for analysing training/qualification performance and specifying the operational environment and performance constraints (p.25). It does not supply EASA-style enumerated dataset-independence or generalisation-bound objectives. As of July 2024; original research plan, not an applicant's completed evidence package. ^f19faa-data
- **Runtime assurance needs evidence about the protector.** The research item "Use of Software Runtime Assurance in AI" (p.25) asks whether the evaluation model was correctly designed, why the allegedly safe secondary system is a backup rather than primary, and what supports confidence in its safe performance. As of July 2024; original research questions, not a finding that a runtime architecture is acceptable or mandatory. ^f19faa-rta
- **Near-term route.** FAA encourages lower-criticality projects, early regulator engagement and "Project-specific issue papers" (p.21); online-adapting learning AI is a lower research priority and needs further research before focused assurance activities (p.22). As of July 2024; original process direction. ^f19faa-route

### Views and summary

FAA proposes retaining performance-based aviation safety obligations and conventional assurance for implementing a model in software/hardware, while developing additional evidence for the learned mathematical function (pp.14–15,20). It discusses assurance arguments about intent, correctness and innocuity. This is a strategic approach, with no quantified confidence or universal dataset-size, monitor-performance or failure-rate acceptance criterion. ^v19faa-model

For this question, the useful content is the regulator's explanation of what ordinary development assurance cannot establish about ML, and the evidence questions it wants research and certification experience to resolve. The roadmap supports early, tailored agreement on the project evidence. It does not itself define a certificate against which an ML product can be listed as approved. The conditional three-to-five-year forecast on p.22 and the policy milestones remain forecasts/plans in this document. The later [[FAA Policy Update - AI Technical Exchange May 2026]] is separate public evidence about process development, not an amendment silently folded into the 2024 text.

The [[FAA Small Airplane Issues List - AI coordination September 2026]] independently confirms a later project-coordination route for domestic small-airplane certification; it is not evidence that the roadmap's scheduled universal guidance has been completed.
