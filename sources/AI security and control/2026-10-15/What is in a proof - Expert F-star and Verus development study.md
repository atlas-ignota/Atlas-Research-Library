---
type: source
kind: paper
title: "What's in a Proof? Analyzing Expert Proof-Writing Processes in F* and Verus"
author: ["Jain, Rijul", "Barke, Shraddha", "Ebner, Gabriel", "Misu, Md Rakib Hossain", "Lu, Shan", "Fakhoury, Sarah"]
issued: 2025-08-01
publisher: "arXiv"
arxiv: "2508.02733"
link: "http://arxiv.org/abs/2508.02733"
license: "CC BY 4.0 on arXiv; PDF redistribution notice differs"
tier: 2
bib: verified
accessed: 2026-10-15
areas: ["AI security and control"]
topics: ["Formal verification effort and specification intent"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: unreviewed
standing: noncanonical
---

# What's in a Proof? Analyzing Expert Proof-Writing Processes in F* and Verus

## Provenance

Found by searching for Verus AI user studies. Read [v1 PDF](https://arxiv.org/pdf/2508.02733v1), §§4–8 and Table1, from the helper's extraction. Bibliography verified. No retained full text: the PDF's first-page notice says posting/redistribution "requires prior specific permission and/or a fee". The arXiv landing page links CC BY4.0, in tension with that PDF notice; the worker instruction to omit full texts carrying such a notice controls this retention decision. The PDF also retains placeholder ACM conference/DOI fields; those placeholders were not used as metadata.

## Who is behind it

University of Washington, UC Irvine and Microsoft Research researchers. Participants all came from Microsoft Research. The narrow expert sample and the authors' own agent case study limit independence and generalization.

## Facts

- The study recruited "eight participants from Microsoft Research" (§4.2), four per language; six were language maintainers/designers and two had intermediate proficiency. Four small tutorial/MBPP tasks were used (§4.1, Table1). Original study, August 2025. ^f1
- Table1 reports "average task duration": binary search took 45.07 minutes in F* and 11.80 in Verus; contiguous sublist 37.06 and 35.35. These are observed task times, with different participants, not an AI/no-AI comparison. Original study, August2025. ^f2
- A separate two-task F* agent case uses o3 (§7.2); its naive baseline uses o4-mini (§7.2.1). Agent solutions take seven/eight verifier calls; the baseline does not succeed within thirty. It counts only "effective" turns, excluding internal agent conversations. Original case study, August2025. ^f3

## Views

- Jain and colleagues recommend early specification drafting, task decomposition and deliberate verifier use (§7), based on observed associations with success. They describe the clusters and agent findings as exploratory under small samples (§8). ^v1

## Summary

This is a genuine measurement of proof developers at work, including edits, time and verifier interaction. It does not establish the productivity effect of giving those developers an AI assistant. The human telemetry study observes proof-writing strategies; the later agent experiment is separate.

The human tasks are small, with a supplied Rust implementation for Verus and implementation/proof work mixed in F*. The paper explicitly warns that they may not represent proof refactoring or multi-module maintenance. Comparing its human durations with agent runtimes from another benchmark would not be a matched estimate of time saved. The two-task agent example also changes the underlying model from the baseline, and verifier-call counts do not capture total cost.

## Key numbers

- §4.2: eight participants, six maintainers/designers (f1).
- Table1: binary search means 45.07/11.80 minutes; sublist 37.06/35.35, F*/Verus (f2).
- §7.2.1: seven/eight agent verifier calls versus baseline failure by thirty (f3).

## Methods and limits

Exploratory telemetry, surveys and clustering; no AI treatment assigned to human developers, no production defect endpoint, no matched maintenance task. Participant selection, task selection and singleton clusters limit inference (§§6,8).
