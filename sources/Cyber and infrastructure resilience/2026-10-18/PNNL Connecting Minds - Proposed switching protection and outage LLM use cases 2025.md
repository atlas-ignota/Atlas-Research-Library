---
type: "source"
kind: "report"
title: "Connecting Minds: AI Use Cases to Bridge Power Systems and Large Language Models for Practical Applications"
author: ["Chen, Yousu","Anderson, Alex"]
issued: "2025"
publisher: "Pacific Northwest National Laboratory"
link: "https://www.pnnl.gov/main/publications/external/technical_reports/PNNL-38003.pdf"
report-number: "PNNL-38003"
accessed: "2026-10-18"
license: "PNNL permission for non-commercial scientific and educational use; https://www.pnnl.gov/important-notices"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["AI control and programming of industrial systems"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Connecting Minds: AI Use Cases to Bridge Power Systems and Large Language Models for Practical Applications

**Provenance.** Read executive summary, switching/protection/outage proposals, deployment considerations and limitations. Cover says May 2025; official publication page says August 6. No DOI found. Full-text archive is wanted; public PDF is linked, but reuse basis was not established in this run.

**Who is behind it.** PNNL researchers, DOE-funded, informed by discovery interviews with utility and supplier specialists. A proposed-use-case catalogue, not a field evaluation.

## Facts

- The report concerns "novel, unsolved problems" (executive summary, p.iv). As of its 2025 edition; original scope statement, not evidence that the examples were deployed. ^f1
- Proposed deployment includes "Security and Access Control" and "Human-in-the-Loop Design" (section 7.2, pp.33-34). Same edition; requirements and advice, not verified controls. ^f2

## Views

- Chen and Anderson argue switching drafts, settings checks and outage studies could combine retrieved documents with topology/clearance data and solver APIs (sections 3.4, 6.3-6.5). Illustrative outputs do not demonstrate control permissions. ^v1
- They warn that "LLMs alone lack precision in complex power engineering calculations" (section 8.1, p.35), supporting hybrid solvers and human validation. No calibrated risk estimate is given. ^v2

## Summary

Twenty proposed applications connect unstructured utility records to engineering workflows. Switching-order generation and protection-setting verification are research targets. The report identifies deployment/data/integration barriers, but supplies no utility production evidence, command allowlist or adversarial benchmark.

## Key numbers

- Twenty use cases in four categories (executive summary).

## Methods and limits

Discovery interviews and conceptual examples. Its p.2 assertion about NERC and real-time EMS cites cloud guidance; it must not be treated as a verified blanket prohibition on operational AI. Appendix outputs were not validated as engineering instructions.

## 2026-10-18 — codex-2 fulltext — gpt-6

### Fact added from this reading

- The catalogue proposes "twenty representative LLM applications" in four categories (Executive Summary, printed p. iv / physical p. 4). As of the May 2025 report; original count of proposed use cases, not a count of deployments. Table 1's category/entry alignment was visually checked. ^c2ft-20261018-f3

### Summary from this reading

Chen and Anderson propose twenty applications in four groups: control-centre operations and event analysis, asset management, planning and analytics, and energy management/protection systems (executive summary, printed p. iv; Table 1, printed p. 2). The catalogue is informed by industry discovery interviews and is explicitly forward-looking. It does not report twenty implemented systems or an experiment comparing an LLM with operators.

Each application is organized around a motivation, objective, implementation components, example input/output and expected benefit. Switching-order creation would combine topology, clearance records and utility procedures; protection-setting verification would compare actual settings with studies, standards and specifications; outage coordination would assemble network models and call simulation tools (§§3.4, 6.3–6.5). The numerical examples are illustrations of the proposed workflows. The report supplies neither evidence that their outputs are correct nor an operational permission architecture allowing them to execute commands.

The deployment discussion recommends connecting language models to structured databases, retrieval and conventional solvers, while handling sensitive infrastructure data, access controls, testing and expert oversight (§7, printed pp. 33–34). The limitations section says language models cannot replace numerical solvers and identifies terminology, legacy-record access, OT integration and mission-critical validation as unresolved barriers (§8, printed pp. 35–36). This supports treating the catalogue as research agenda evidence rather than current deployment evidence. Its assertion about NERC guidance remains the authors' interpretation; the conversion did not independently verify that interpretation against the underlying rules.

### Methods and limits from this reading

The PDF title, byline, executive summary, contents, Table 1, switching/protection/outage sections, deployment considerations, limitations and references were inspected. The complete report was converted, but the example calculations and cited sources were not independently validated.
