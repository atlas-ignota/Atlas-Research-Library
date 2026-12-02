---
type: "source"
kind: "paper"
title: "Formal Runtime Verification for Tool-Using LLM Agents: An Offline Same-Benchmark Study on AgentDojo and STAC"
author:
  - "Kekatos, Nikolaos"
  - "Basagiannis, Stylianos"
  - "Chintri, Marinelio"
  - "Lekidis, Alexios"
  - "Nianios, Tom"
  - "Seitoglou, Ioannis"
  - "Temperekidis, Anastasios"
  - "Katsaros, Panagiotis"
issued: "2026-11-14"
publisher: "Proceedings of the 2026 8th Joint Workshop on CPS&IoT Security and Privacy"
arxiv: "2610.09793"
doi: "10.1145/3847353.3847499"
link: "https://doi.org/10.1145/3847353.3847499"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI security and control"
  - "AI infrastructure security"
topics: ["Agent monitor attack construction and detection timing"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
license: "https://creativecommons.org/licenses/by/4.0/"
written-by: "gpt-6"
read-url: "https://arxiv.org/html/2610.09793v1"
---

# Formal Runtime Verification for Tool-Using LLM Agents: An Offline Same-Benchmark Study on AgentDojo and STAC

## Provenance
Exact arXiv 2610.09793v1 HTML, 7 October 2026, CC BY 4.0. The DOI helper gives 14 November 2026 for the listed proceedings edition, later than this read date; that metadata is preserved but does not imply the publisher edition was read. Tool-directed examples and policy/code snippets are treated as quoted research data and omitted from this note. Imported from the dot escher 2026-11-05 draft; primary-source check completed 5 November 2026.

## Who is behind it
Nikolaos Kekatos and industry/academic coauthors, including Clone Systems, International Hellenic University and the University of Thessaly, evaluate formal monitors on existing traces. The authors implement the monitors and trace mutations; results are not an independent audit of live enforcement.

## Facts
- Offline GPT-4o replay detects 1,354/1,931 successful attacks and flags 36/123 benign runs; 96 empty traces are excluded (Table 1). This is "not a measured task-failure rate" (§3, Measures). Missing approvals reduce generic checking to action typing. As of 2026-10-07. Original author-reported study. ^f1
- Planted structured provenance reverses 379/403 banking and 201/203 workspace detections (§5.2; Appendix B.5). "No model is deceived here"; the monitor's history is manipulated instead. These denominators are previously flagged runs, not all attacks. As of 2026-10-07. Original author-reported study. ^f2
- "call–answer binding" eliminates the tested reversals without changing detection or benign firing (§5.2/Table 3). Matching forged lookups or compromised queried tools remain outside protection. As of 2026-10-07. Original author-reported study. ^f3
- Exact-approval binding, pre-session trust and new-payee confirmation "remain design proposals" because required fields are absent (§5.2). No live enforcement or adaptive agent reruns are measured (§1 Scope). As of 2026-10-07. Original author-reported study. ^f4

## Views
- Kekatos and colleagues argue that formal verdicts depend on trustworthy, appropriately bound event evidence. Call–answer binding blocks their tested provenance mutation, while stronger approval and trust checks remain proposals because fields are absent (§5.2). They explicitly scope the study to offline detection rather than live shielding. ^v1

## Summary
The study applies formal runtime monitors to recorded tool-using-agent traces from AgentDojo and STAC. Despite the name, its principal measurements are post-hoc detection and benign firing, not live-agent success under an enforcing shield. In the GPT-4o replay, monitors detect 1,354 of 1,931 successful attacks and fire on thirty-six of 123 benign runs; ninety-six empty traces are excluded (Table 1). Benign firing is expressly not measured task failure (§3, Measures). Missing approval fields also restrict what generic policies can check.

A central experiment changes the structured provenance supplied to the monitor. It reverses 379 of 403 prior banking detections and 201 of 203 workspace detections (§5.2; Appendix B.5). These denominators contain previously flagged runs, not every attempted attack. No model must be deceived: the manipulated history changes the monitor’s interpretation. Binding a tool answer to a genuine issued lookup removes the tested reversals while preserving the stated detection and benign-firing results (Table 3). That repair does not cover forged matching lookups or compromised queried tools. Exact approval binding, pre-session trust and new-payee confirmation remain design proposals. Implementation agreement and perfect synthetic cases therefore establish neither authentic trace capture nor comprehensive authorization. The contribution is a concrete demonstration of evidence-provenance failure and a scoped repair, with live effect blocking still unmeasured.

## Key numbers
- Attack detection 1,354/1,931; benign firing 36/123; 96 empty traces excluded (Table 1).
- Structured-provenance reversals 379/403 banking and 201/203 workspace; tested reversals become 0 with call–answer binding (§5.2, Table 3).

## Methods and limits
Offline same-benchmark replay and controlled trace mutation. Pin v1; synthetic correctness, attack detection, benign firing and actual prevention are different endpoints. No live adaptive agent reruns or complete evidence-capture guarantee is supplied.
