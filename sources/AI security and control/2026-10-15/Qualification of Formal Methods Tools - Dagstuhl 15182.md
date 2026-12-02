---
type: "source"
kind: "report"
title: "Qualification of Formal Methods Tools (Dagstuhl Seminar 15182)"
author: ["Cofer, Darren","Klein, Gerwin","Slind, Konrad","Wiels, Virginie"]
issued: 2015
publisher: "Dagstuhl Reports (DagRep)"
doi: "10.4230/DAGREP.5.4.142"
link: "https://drops.dagstuhl.de/entities/document/10.4230/DagRep.5.4.142"
license: "CC BY 3.0 Unported, except where otherwise noted"
tier: 2
bib: "verified"
accessed: "2026-10-15"
areas: ["AI security and control"]
topics: ["Formal verification effort and specification intent"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Qualification of Formal Methods Tools (Dagstuhl Seminar 15182)

**Provenance.** DOI bibliography helper verified title, editors, year, publisher and nonretracted state. Read executive summary, Mark Lawford's nuclear qualification account (§3.6, pp.150–151), and relevant verifier discussions in the [original PDF](https://drops.dagstuhl.de/storage/04dagstuhl-reports/volume05/issue04/15182/DagRep.5.4.142/DagRep.5.4.142.pdf); text receipt downloads/bc9796613876c43e.txt. The full seminar proceedings were not closely read.

**Who is behind it.** Editors from Rockwell Collins, NICTA and ONERA; contributors include tool researchers and industrial assurance practitioners. Lawford is a McMaster formal-methods researcher reporting project experience. Expertise on tool mechanisms, with an interest in usable formal methods; no regulator-issued approval instrument is supplied.

## Facts

- Lawford reproduces IEC61508-3 edition2 §7.4.4.5: T2/T3 tools require reliance/failure-mechanism assessment and, where mechanisms are identified, "appropriate mitigation measures shall be taken" (§3.6, p.150). As of2015 account; repeats the2010 standard, whose entire tool clause was not independently read. See [[IEC 61508-3 - Software tools scope and 2026 draft]]. ^f1
- In his Darlington redesign PVS account, the selected mitigation was to "redo all proofs manually" (§3.6, p.150). As of the historical project described in2015; original practitioner report. The final manual checks were to guard against a PVS false-success bug; this is a pre-LLM use, not AI-generated proof acceptance. ^f2

## Views

- Lawford argues PVS could still accelerate intermediate design checks even when final proofs required manual repetition, and proposes a revised toolbox using PVS plus an SMT solver to reduce manual review (§3.6, pp.150–151). No numerical saving or completed approval of that proposed approach is reported. ^v1

## Summary

This account links the tool-class vocabulary to an actual assurance burden. A verification tool can fail dangerously by accepting a false claim even though it cannot directly emit the deployed executable. Lawford therefore classifies the PVS usage as T2 and quotes the requirement to examine reliance and failure mechanisms and mitigate those mechanisms. That is a more specific statement than saying the tool merely needs documentation or a generic certificate.

The historical PVS workflow retained manual checking for final work products while using automation during design iteration. That illustrates a possible productivity benefit with independently checked outputs, together with the remaining verification cost. It also explains why mathematical soundness alone does not eliminate implementation assurance: the wrong success result may originate in the prover. The proceedings discuss qualification and result checking across several domains, but do not show a modern generative model or an AI-written proof receiving regulator credit.

This note supplies accessible expert repetition of a particular normative2010 clause, rather than pretending the full IEC standard was read. The emerging2026 edition must be checked separately before applying this exact clause to a new project. [[Formal Methods Tool Qualification - NASA 2017]] develops a later, more detailed qualified-checker approach.

## Key numbers

- Seminar15182: April26–29,2015; report pp.142–159.
- §3.6 p.150 quotes IEC61508-3 §7.4.4.5; no measured AI-tool reliability, certification rate or cost saving.

## Methods and limits

Workshop participant reports and proposals, with mixed original accounts and cited standards/history. The source predates LLM coding/proving. Historical Darlington regulatory records and the full2010/2026 IEC normative clauses were not recovered; no inference of AI-specific approval follows.
