---
type: "source"
kind: "paper"
title: "Can Large Language Models Help Students Prove Software Correctness? An Experimental Study with Dafny"
author: ["Carreira, Carolina","Silva, Álvaro","Abreu, Alexandre","Mendes, Alexandra"]
issued: "2025-06-27"
publisher: "arXiv"
arxiv: "2506.22370"
link: "http://arxiv.org/abs/2506.22370"
tier: 2
license: "arXiv non-exclusive distribution license; no general redistribution permission verified"
accessed: "2026-10-17"
areas: ["AI security and control"]
topics: ["Human effort in AI-assisted formal verification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Can Large Language Models Help Students Prove Software Correctness? An Experimental Study with Dafny

## Provenance
Found through searches for measured Dafny developer trials. Read the author-hosted PDF at [Mendes's publication page](https://archimendes.com/publication/2025/sefm_dafnystudy/SEFM_DafnyStudy.pdf), especially §§3–5 and 7. Bibliography helper verified matching arXiv metadata. Also checked the latest arXiv v4 (September 7, 2025), including its p. 9 results: it retains the same arithmetic discrepancy and placeholder supplementary footnote. The author-hosted and arXiv copies belong to the same work.

## Who is behind it
Researchers at Carnegie Mellon, Lisbon/INESC-ID and Porto/INESC TEC study 14 master's students from the last author's course. FCT/VeriFixer and doctoral grants supported the work. The instructors designed tasks and researchers graded them; this is an educational experiment, with possible course-specific selection and assessment effects, not a vendor productivity audit.

## Facts
- The study recruited "14 participants" from a 2024/25 master's elective (§3.1, pp. 6–7). Each completed Queue and Tree tasks, one with AI and one without; task and AI order used balanced bucketed randomization. Original 2025 experiment. ^f1
- Each problem allowed a maximum of "30 minutes" (§3.1, p. 5). One subtask implemented a supplied contract; another required specification and implementation from prose. Original 2025 experiment; this is a time budget, not a measured completion-time saving. ^f2
- The interface used "gpt-4_1-2025-04-14" with default parameters (§3.1, p. 5), logged prompts/responses, and all participants used Dafny 4.10.0 with documentation in a restricted lab environment (p. 6). Original 2025 intervention. ^f3
- Researchers evaluated solutions on a "0–20 point scale" (§3.2, pp. 7–8), weighting expected steps and separating specification from implementation, with iterative two-researcher coding and consensus. Original 2025 assessment; a rubric grade is not an accepted-artifact verifier-success rate. ^f4
- Average assisted and unassisted grades were "17.39 and 9.36" (§4, p. 9). All 14 passed assisted, versus five unassisted; reported paired-test p=0.0002. Original 2025 results. The same paragraph reports a 5.04-point gain with CI[4.59, 11.47] and d = 1.55, although the stated means differ by8.03. The discrepancy is unresolved; this note does not silently correct the effect estimate. ^f5
- On the assisted subtask requiring specification and implementation, participants scored "2.92 points lower" on the specification task (§4, p. 9), reported p=0.003, CI[−4.64,−1.19], after removal of one outlier for normality. Original 2025 within-subtask analysis, not a separate specification-time measurement. ^f6

## Views
- Carreira and colleagues argue that LLM use can support verification education, with gains associated with prompting quality, while recommending challenges that make students engage with the formal reasoning (§§5–7). Their small single-course study does not establish professional productivity or learning retained after tool withdrawal. ^v1

## Summary
This is an actual comparison of the same people working with and without AI. It balances whether students receive ChatGPT on the first or second problem, as well as problem assignment. Both problems concern data structures: a circular-buffer queue and a binary search tree. They supply base code, ghost fields and a validity predicate; students implement an operation with a given contract, then specify and implement another from natural-language requirements. The wrapper fixes the model and logs interaction, making the intervention clearer than trials allowing unrestricted mixtures of tools.

The outcome is quality under an equal thirty-minute budget. The grading rubric credits intermediate steps, distinguishes implementation and specification, and can penalize unnecessary incorrect additions. Thus the higher assisted grades are evidence about how much correct work students produced under these conditions. They do not tell us how many minutes a professional would save reaching the same verified result. The assisted specification portion remained weaker than implementation on the combined task.

The numerical inconsistency between the reported means and reported mean gain needs resolving against participant-level grades. The accessible author's copy does not expose its promised supplementary package through the placeholder footnote. No independent reproduction was run. The study does not measure time spent reviewing model-written contracts, specification errors surviving production acceptance, integration, or later updates.

## Key numbers
- §3:14 participants; two problems/person; 30 minutes/problem (f1–f2).
- §4 p. 9: assisted/unassisted means 17.39/9.36; passing 14/14 versus 5/14; unresolved 5.04-versus 8.03 difference (f5).
- §4 p. 9: specification portion 2.92 points below implementation in the assisted combined subtask, after one exclusion (f6).

## Methods and limits
Balanced randomized within-person crossover; small voluntary student sample from one course, one model and two tasks. The study fixes an effort budget and grades the resulting artifact, rather than timing matched completed work. Prompt analysis and trust reports are not independent causal estimates of effective prompting. No professional reviewer or maintained-project outcome.
