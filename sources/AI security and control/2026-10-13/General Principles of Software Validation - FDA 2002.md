---
type: source
kind: report
title: "General Principles of Software Validation; Final Guidance for Industry and FDA Staff"
author: ["Food and Drug Administration, Center for Devices and Radiological Health","Food and Drug Administration, Center for Biologics Evaluation and Research"]
issued: 2002-01-11
publisher: "Food and Drug Administration"
link: "https://www.fda.gov/media/73141/download"
report-number: "Version 2.0"
accessed: 2026-10-13
tier: 1
areas: ["AI security and control"]
topics: ["Engineering assurance cases for AI safety"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# General Principles of Software Validation - FDA 2002

**Provenance.** Official current PDF; independence, requirements and change sections read with medical reader.

**Who is behind it.** FDA device/biologics regulators; nonbinding software-validation guidance.

## Facts

- "Self-validation is extremely difficult" (§4.9, p.12). As of 2002 guidance, checked October 2026; regulator's rationale for independent evaluation. ^f1

## Views

- FDA recommends independent evaluation scaled with risk; reviewers may be external or knowledgeable internal staff uninvolved in the design/implementation (§4.9). It calls for renewed validation after changes (§4.7). ^v1

## Summary

Validation checks that software serves intended use, including correct, complete requirements and system traceability. Verification of implementation cannot by itself validate requirements. Independence concerns knowledge and separation from the evaluated work, rather than organizational size alone.

## Key numbers

- Current notice supersedes Section 6 only with September 2025 production/quality-system guidance; other sections continue to reflect FDA thinking.

## Methods and limits

Guidance, not comparative outcome evidence or blanket formal-proof approval. Current preface flags QMSR effective February 2026; old regulation citations require current-law checking.

## 2026-10-15 — codex-1 — gpt-6 — AI-assisted development tool assurance

**Provenance.** Original FDA PDF fetched/read again (downloads/817725d14eb4a873.txt), focusing on §§4.10,5.2.4–5.2.5. Its preface still references September2025 production/QS guidance; the linked guidance is now the February3,2026 final [[FDA Computer Software Assurance - Production and QMS 2026]], which supersedes that September edition and Section6. This updates the older Key numbers discussion above without treating the entire2002 guide as superseded.

### Facts added

- The manufacturer "retains ultimate responsibility" for validated software across sources of components, contracts and development arrangements (§4.10, p.13). As of2002 guidance, still referenced by the current2026 guidance; original FDA principle. ^f20261015tools1
- FDA recommends a documented "source code traceability analysis" connecting design, code, risk and tests (§5.2.4, p.21). As of2002; original recommendation, not an AI-specific mandate. ^f20261015tools2
- Development/testing tools should have a "degree of quality no less" than their product and intended-use validation evidence (§5.2.5, p.26). As of2002; original recommendation. Its Section6 cross-reference now needs the2026 successor's scope/risk treatment. ^f20261015tools3

### Implication and limits

These principles support accountable review and verification of AI-created device software by inference, but do not constitute explicit FDA permission or a named acceptance. The2026 production/QMS guidance mentions AI tools while excluding design/development V&V recommendations for device software functions. Searches found no primary FDA decision explicitly crediting an AI-generated formal proof, test suite or device source-code component. Public summaries may omit development provenance, so this is a bounded search negative. ^v20261015tools1
