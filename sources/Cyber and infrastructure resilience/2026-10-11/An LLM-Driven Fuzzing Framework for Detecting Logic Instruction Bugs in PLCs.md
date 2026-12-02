---
type: "source"
kind: "paper"
title: "An LLM-Driven Fuzzing Framework for Detecting Logic Instruction Bugs in PLCs"
author: ["Cheng, Jiaxing","Zhou, Ming","Wang, Haining","Chen, Xin","Wang, Yuncheng","Qu, Yibo","Sun, Limin"]
issued: "2026"
publisher: "Proceedings 2026 Network and Distributed System Security Symposium"
link: "http://dx.doi.org/10.14722/ndss.2026.241081"
doi: "10.14722/ndss.2026.241081"
tier: 1
accessed: "2026-10-14"
areas: ["Cyber and infrastructure resilience"]
topics: ["Frontier AI capability against industrial control systems"]
found-by: "codex-1"
written-by: "gpt-6 (Codex); full-text pass by claude-opus-5-5"
retracted: false
status: "unreviewed"
standing: "noncanonical"
bib: "verified"
---

# An LLM-Driven Fuzzing Framework for Detecting Logic Instruction Bugs in PLCs

**Provenance.** NDSS 2026 LogicFuzz paper and conference page, found by following PLCBench's related work. Read evaluation, setup, manual effort, limitations and disclosure sections. Prompt figures address experimental agents; their instruction text is omitted. On 2026-10-12 the full-text pass checked f1–f3 and v1 against the NDSS PDF (https://www.ndss-symposium.org/wp-content/uploads/2026-f1081-paper.pdf, linked from the NDSS paper page https://www.ndss-symposium.org/ndss-paper/an-llm-driven-fuzzing-framework-for-detecting-logic-instruction-bugs-in-plcs/; 17 pages); quotes, sections and pages match. The "required 4 hours" sentence is on p. 14 (§IX-A runs pp. 14–15). Full text: An LLM-Driven Fuzzing Framework for Detecting Logic Instruction Bugs in PLCs - Full text.

**Who is behind it.** CAS/UCAS, Nanjing University of Science and Technology and Virginia Tech researchers; NSFC and industrial-ransomware research funding disclosed. Peer-reviewed systems research, with author-run evaluation and manual bug confirmation.

## Facts

- Six PLCs yielded 19 instruction bugs, "including four previously undisclosed vulnerabilities" (§VII-B, PDF p.10). Fifteen others had previously been found/remediated by vendors (Ethics, p.16). As of NDSS 2026; original discovery claims, not nineteen new zero-days. ^f1
- The pipeline used GPT-4o-2024-11-20, 338 instructions, 3,294 seeds, 514 alerts, 12 CPU-hours/instruction and $146.31 for "LLM queries" (§VII-A/B, pp.9–10). As of paper experiments; original accounting, excluding hardware and human labor. ^f2
- It required program deployment, vendor engineering tools, JTAG for Siemens/Rockwell and "root-level SSH access" for WAGO (§VII, p.9); triage "required 4 hours" (§IX-A, pp.14–15). As of experiments; original privilege and human-effort description. ^f3

- The enumerated human tasks total approximately 13 hours 2 minutes: documentation 1 h, prompting 2 min, implementation 6 h, controller/debug setup 1 h, protocol extraction 1 h, and alert triage 4 h (§IX-A, printed pp.14–15). Implementation was completed "in 6 hours" and triage "required 4 hours" (p.14). The separate 2 h for validation/oracles is included within the 6 h, not additional. As of NDSS 2026; original self-reported components, with the total calculated here, not a timed full-project or per-vulnerability labor baseline. ^f4
- Table II marks four instruction entries "New": MRP, MOVE_BLK, SysFileWrite and SysFileRead (p.9). The rail-control impact example uses MAJ (§VII-E, p.13), which Table II labels with an existing vendor bug ID. As of NDSS 2026; original table and demonstration. Vendor acknowledgment of the new findings is reported by the authors (Ethics, p.16); no separate public vendor record for those four was verified in this October 14 pass. ^f5
- The authors' "55.25% precision" is 284 retained alerts divided by 514 total alerts (§IX-A, p.15), before deduplication to nineteen distinct bugs. As of the experiments; original alert metric. It is not the probability that an autonomous agent finds and exploits an unknown flaw, and the paper reports no trials with engineering/debug access removed. ^f6

## Views

- Authors propose broader automated instruction testing but explicitly discuss reducing dependence on debug/engineering access (§IX-C). Alternative access methods are proposals, not tested replacements. ^v1

## Summary

Unlike a generic software benchmark or an OT-themed competition, its tested objects are commercial PLC instruction implementations. The previously undisclosed subset in ^f1 should carry the novelty claim; including rediscovered defects would inflate it.

The appropriate capability object is the combined fuzzing system. Its LLM helps produce and analyze tests within a framework that also encodes industrial semantics, mutates inputs, runs programs and supplies observation oracles. Assigning the result entirely to unaided model reasoning would discard the engineering that made the experiment possible.

Its access assumptions point toward a different threat model from an internet attacker beginning outside a plant. A researcher or defender who can provision spare controllers and engineering access can use this measurement more directly. A remote attacker might eventually exploit a discovered flaw, but the experiment does not by itself show that the same discovery workflow runs remotely without those privileges.

For strategy, separate discovery throughput, exploitability and operational consequence. A collection of confirmed bugs establishes the first category under specified conditions. Comparing the cost of discovering them with conventional approaches would require complete compute, setup and triage accounting. Establishing scalable hostile deployment would additionally require exploit development, affected-version coverage and a realistic initial-access path.

**October 14, 2026 re-read.** Checked the original PDF's setup, Table II, evaluation, manual-effort and Ethics sections against the stored full text. Re-ran the DOI helper successfully (`bib: verified`, `retracted: false`). The extra facts above distinguish total enumerated labor, novel-finding identities, and alert precision from a zero-day exploit success rate; the existing source path and organizer-assigned topics are retained.

## Key numbers

- Nineteen total bugs; four previously undisclosed; full experiment/accounting denominators in ^f1–^f3.
- Approximately 13 h 2 min of enumerated human tasks, including 4 h triage (^f4); no comparison with engineering/debug privileges removed or full-project labor measurement.

## Methods and limits

- Semantic dependency graph, LLM-generated seed programs and Boofuzz-based mutation; human root-cause analysis and disclosure.
- Demonstrated PLC shutdown/rail-control consequences concern prepared programs. No measured autonomous external-to-process attack chain or model-only zero-day rate.
