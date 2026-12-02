---
type: "source"
kind: "paper"
title: "Automatic Generation of Formal Specification and Verification Annotations Using LLMs and Test Oracles"
author: ["Faria, João Pascoal","Trigo, Emanuel","Honorato, Vinicius","Abreu, Rui"]
issued: "2026-01-19"
publisher: "arXiv"
arxiv: "2601.12845"
link: "http://arxiv.org/abs/2601.12845"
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

# Automatic Generation of Formal Specification and Verification Annotations Using LLMs and Test Oracles

## Provenance
Found by searching for Dafny assistant user studies. Read the helper's v1 PDF, especially §§6.4–7.2 (pp. 16–22), and checked the usability results against the primary HTML. Bibliography helper verified the matching work. A preprint intended for Science of Computer Programming, rather than evidence of publication there.

## Who is behind it
University of Porto, INESC TEC and INESC-ID researchers evaluate their own annotation pipeline and IDE extension. The usability sample consists of students on a formal-methods course, not professional verification engineers. The manual contract comparison is an author evaluation; no independent replication is reported.

## Facts
- The controlled usability study used "7 participants" and "42 tasks" (§7.2, p. 22): master's students with six weeks of Dafny experience, each doing three tasks manually and three with the assistant. Original study reported January 2026; execution date is not stated. ^f1
- For these students and tasks, the reported mean is "6.2 min" with the assistant versus 11.1 minutes manually (§7.2, p. 22). Each exercise had a fifteen-minute cap and the entire session a one-hour cap. Original January 2026 report; the timing instrument, failed-task treatment and exact assistant model used in this study are not specified. ^f2
- The reported task "Success rate" is 85.7% assisted versus 42.1% manually (§7.2, p. 22) accompanies SUS 74.6/100. Original January 2026 report. The manual percentage is not an integer fraction of the apparent 21 assigned manual tasks; analyzed denominators/exclusions are unexplained. No confidence interval or significance test is supplied for this comparison. ^f3
- Authors "manually compared" the generated pre/postconditions against expert solutions (§6.4, pp. 16–18). They report 106/110 logically equivalent contracts and four mismatches: one stronger postcondition and three weaker preconditions. Original January 2026 corpus review. These figures are confirmed in the prose on p. 18, rather than inferred from the extracted table layout. ^f4
- The review sample used the selected verified solution for 108 solved programs, and the "first version generated" for the two unsolved programs (§6.4, p. 18). Newly added negative tests prompted correct regeneration for all four mismatches. Original January 2026 account; four mismatches cannot be reported as four accepted failures out of 108. ^f5
- In a separate inspection of 165 failed Opus 4.5 repair attempts excluding syntax errors/timeouts, the method body verified but "tests failed" in seven cases (§6.4, p. 18), owing to weak/missing postconditions. Original January 2026 experiment; the denominator is failed attempts, not accepted programs or student tasks. ^f6

## Views
- Faria and colleagues interpret the usability study as evidence that assisted annotation can improve task success and completion time (§7.2). The sample is small, and the reported statistics do not resolve the denominator and timing questions above. ^v1
- They recommend manual inspection because models can insert assumptions, disable termination checking or simplify implementations (§6.5, p. 20). The paper does not measure the cost or sensitivity of that inspection. ^v2

## Summary
The assistant supplies and repairs preconditions, postconditions, loop invariants and proof helpers for existing Dafny code, with verifier diagnostics and assertions in supplied test methods. The human study is unusually relevant because it compares people doing the work, rather than measuring a model's proof-success benchmark. Tasks cover Catalan numbers/prime checking, minimum/heap checks, and selection sort/array reversal. One group of four uses the assistant for the first problem in each pair; the other three use it for the paired problem. The paper calls this a crossover design, but does not describe random assignment.

The reported time difference is informative as a small usability observation. It is not a reliable estimate of professional verification speedup without the timing records, failure/censoring rule, study model and analyzed denominator. The main automated experiment's multimodel configuration should not be silently assigned to the student trial.

The manual review adds a different kind of evidence. A verified implementation and passing positive tests still left contracts that differed from the intended interface: returning the first matching array position was stronger than a request allowing any match; permitting empty input was weaker than an explicit nonempty-input requirement. Negative assertions expected to fail exposed these edge cases. This was retrospective author review of a selected corpus, not a blinded experiment comparing reviewer sensitivity or time. Test creation, contract review, correction effort and maintained integration are not timed.

## Key numbers
- §7.2 p. 22: seven students, 42 assigned tasks; reported means 6.2/11.1 minutes; reported success 85.7/42.1%; SUS 74.6 (f1–f3).
- §6.4 p. 18:106/110 equivalent contracts; four mismatches in a mixed solved/unsolved sample; seven weak-contract failures among 165 selected failed attempts (f4–f6).

## Methods and limits
Small student crossover; no professional or maintenance task, independent replication, blinded review, review-time comparison, or postacceptance defect endpoint. Success is obtaining verification using supplied tests, not complete stakeholder-intent validation. Main benchmark model accuracy and API latency are separate from the human measurements. No task-level study records were rerun here.
