---
type: source
kind: paper
title: "Benchmarking and validation of prompting techniques for AI-assisted industrial PLC programming"
author: ["Adnyana, Ketut", "Schwung, Andreas"]
issued: 2026-03
publisher: "Machine Learning with Applications"
link: "https://doi.org/10.1016/j.mlwa.2025.100804"
doi: "10.1016/j.mlwa.2025.100804"
accessed: 2026-10-17
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["AI control and programming of industrial systems"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# LLM-PLC-AS: rubric scores and unresolved runtime evidence

**Provenance.** Read the publisher edition from the [university archive](https://publikationen.fhb.fh-swf.de/servlets/MCRFileNodeServlet/fhswf_derivate_00002845/Benchmarking%20and%20validation%20of%20prompting%20techniques%20for%20AI%20assisted%20industrial%20PLC%20programming.pdf), including methods, results and limitations; visually checked Tables 6, 7, 23 and 24 on pp.11,12,24. DOI bib matches and gives the March 2026 issue; the PDF separately dates online publication November 27, 2025. Also inspected the linked [September 5, 2025 Zenodo v1 supplement](https://zenodo.org/records/17064906), DOI 10.5281/zenodo.17064906, whose bib matches its separate dataset title. Prompting benchmarks for industrial PLC code - Full text preserves the CC BY 4.0 publisher PDF text.

**Who is behind it.** Adnyana is affiliated with RAT-Spezielmaschinen GmbH; Schwung with South Westphalia University of Applied Sciences' automation department. They evaluate their own framework and report three engineering reviewers; no competing interests declared. Calling other LLMs independent evaluators does not establish a separate research-team replication.

## Facts

- The article benchmarks "21 fixed prompting techniques on 25 real-world use cases" (abstract, p.1), using ST/IL and lexical, LLM and expert scoring. Original author study, available online "27 November 2025" (p.1); verified issue metadata is March 2026. ^f1
- Its declared boundary is explicit: "Safety verification in this study is limited to logical and semantic validation." (§6.3, p.25). Table 6 marks logical/code-level coverage Yes, simulated/HIL No, physical/runtime No (p.11, rendered rows checked). Original stated scope. ^f2
- Table 7 reports LLM-PLC-AS semantic correctness 94.8%, safety compliance 92.3% and functional determinism 95.5%; the first column is headed "Semantic correctness (%)" (p.12, rendered row/columns checked). Original rubric results, not the fraction of controllers physically safe. Candidates undergo specified exit/review criteria before scoring (p.6). ^f3
- Prose says CoC beats PoT significantly on every dimension (p.23), but Table 23 labels the safety-compliance comparison "0.140 (ns)" (p.24, rendered row checked). Original internal inconsistency; the all-dimensions significance statement is not supported by that row. ^f4
- Table 24 nevertheless reports safe-state reaction times in milliseconds and simulated fault-recovery results (§5.8, p.24). Its LLM-PLC-AS row gives 78 ms, 97.4% recovery, 96.8% interlock detection; column label "Safe-State Reaction Time (SSRT, ms)" (rendered table checked). These are reported claims; the sections read do not establish an execution environment or clock provenance reconciling them with f2. No physical-validation result is accepted here. ^f5
- The linked Zenodo v1 lists one file, "21_Prompt_25_case_experiments.docx" (Files; September 5, 2025). Its ZIP inventory and targeted document-XML inspection provide task/prompt/protocol material, without separate evaluation scripts or generated-result files; journal result values were not found in those targeted searches. Original archive inspection on 2026-10-17, not a rerun or an exhaustive semantic audit of the DOCX. ^f6

## Views

- Adnyana and Schwung argue that fixed prompt structure and layered review can improve deterministic PLC generation. They recommend expert acceptance gates and future HIL validation. Their stronger reproducibility and industrial-safety language exceeds what the inspected archive and explicit runtime boundary establish; this is this note's assessment, grounded in f2–f6. ^v1

## Summary

LLM-PLC-AS compares prompting styles across author-selected industrial tasks. BLEU supports lexical comparison, other LLMs score semantic rubrics, and engineers supply review. These are multiple forms of assessment within one experiment. The paper cites LLM4PLC and Agents4PLC as related work; it does not reproduce their original experiments or SemaPLC's repaired benchmark.

The most useful evidence is the explicit distinction between logical checks and future simulated/physical validation. Table 7's high percentages must retain their rubric interpretation. Two inconsistencies qualify stronger claims: Table 23's nonsignificant safety comparison conflicts with the prose, and Table 24's runtime-like measurements lack a demonstrated reconciliation with the stated no-runtime scope. The linked archive's prompt/task document does not, by itself, reproduce the journal experiment. The table values are preserved for attribution, not endorsed as hardware evidence.

## Key numbers

- 21 prompting techniques; 25 tasks (abstract/§3).
- LLM-PLC-AS rubric: 94.8%, 92.3%, 95.5% (Table 7, p.12).
- Safety comparison p = 0.140, nonsignificant (Table 23, p.24).
- Claimed 78-ms reaction result (Table 24) has unresolved execution provenance.

## Methods and limits

Own task design, reference answers, human review and LLM judges; lexical similarity is not functional equivalence. High agreement among judges does not substitute for independent execution. Runtime/HIL exclusion, internal inconsistencies and incomplete inspected replication materials limit use as safety evidence. The archive predates the final article; an updated artifact might exist elsewhere but was not found. Physical commissioning is not measured.
