---
type: "source"
kind: "report"
title: "Computer Software Assurance for Production and Quality Management System Software: Guidance for Industry and Food and Drug Administration Staff"
author: ["Food and Drug Administration"]
issued: "2026-02-03"
publisher: "Food and Drug Administration"
link: "https://www.fda.gov/media/188844/download"
report-number: "GUI00017045"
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

# Computer Software Assurance for Production and Quality Management System Software: Guidance for Industry and Food and Drug Administration Staff

**Provenance.** Current final FDA guidance, found through AI development-tool searches and read in original PDF: scope, risk framework, intended use, assurance methods and records closely; examples skimmed. Cover supersedes September24,2025 guidance. This is the actual February2026 text, not the earlier draft or first final edition.

**Who is behind it.** FDA CDRH and CBER, consulting other FDA offices. Institutional final thinking on production/QMS assurance, with a least-burdensome risk-based stance. Guidance is nonbinding except where it cites actual statutory/regulatory obligations.

## Facts

- The framework explicitly includes "artificial intelligence/machine learning tools" used in production or QMS (§V.A, p.6). As of February3,2026; original FDA scope, not blanket acceptance of an AI coding assistant. ^f1
- Its scope excludes recommendations for design/development V&V requirements for "device software functions" (§III, p.4). As of final guidance; original explicit boundary. ^f2
- Applicable software must be validated for its "intended use" under cited ISO13485 subclauses4.1.6,7.5.6,7.6 (§V.A.1, p.6). As of guidance; FDA explanation of requirements incorporated through Part820, with applicable feature/function scope. ^f3
- Records should provide "sufficient objective evidence" of intended performance and risk assessment (§V.A.6, p.17). As of guidance; original FDA recommendations, including issues, conclusions, assessor/date and appropriate review/approval. ^f4

## Views

- FDA recommends selecting assurance effort according to foreseeable device-safety and process consequences, making use of appropriate testing, supplier evidence, output checks and monitoring (§V.A.2,4–6). It permits different approaches when applicable legal requirements are met. No AI-specific performance threshold or accepted code-generation project is identified. ^v1

## Summary

This is a real, explicit FDA acknowledgment of AI/ML tools, but it has a narrower object than AI-authored device software. It covers computers and automated systems used in manufacturing and quality management, including supporting tools that test or automate testing of that software. Whether an application falls inside depends on its intended role, rather than whether it is cloud-hosted or labelled AI.

The guidance connects validation to ISO13485 as incorporated into the QMSR effective February2,2026, and replaces the older Section6 production/quality-system material in [[General Principles of Software Validation - FDA 2002]]. It permits risk-based combinations of scripted/unscripted testing, automated records and evidence from suppliers, with more rigorous assurance where failures foreseeably compromise safety. A manufacturer must still justify intended use, risk and adequate assurance; allowing digital evidence does not mean trusting an LLM's unsupported test or proof claim.

For the device's own software, the scope section expressly points elsewhere. This document cannot support a claim that FDA has approved AI-generated device source code, or a specific AI-produced formal proof, as marketing-submission evidence. No such named acceptance was verified in this research.

## Key numbers

- Issued February3,2026, following QMSR effectiveness February2; supersedes September24,2025 edition (cover, p.2 note3).
- Scope p.4; AI-tool inclusion p.6; evidence records p.17. These are locations, not efficacy measurements.

## Methods and limits

Final guidance, no comparative validation experiment or approval cohort. Legal citations should be interpreted in the applicable QMSR context; broad pre-2026 references to former §820.70(i) are insufficient for current obligations. The guidance is neither a ban nor an approval of GenAI development for device functions.
