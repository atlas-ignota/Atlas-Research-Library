---
type: "source"
kind: "paper"
title: "An experimental evaluation of the assumption of independence in multiversion programming"
author: ["Knight, John C.","Leveson, Nancy G."]
issued: 1986
publisher: "IEEE Transactions on Software Engineering"
link: "http://dx.doi.org/10.1109/TSE.1986.6312924"
doi: "10.1109/tse.1986.6312924"
accessed: "2026-10-15"
tier: 1
areas: ["AI security and control"]
topics: ["Reliability of multi-agent AI teams"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# An experimental evaluation of the assumption of independence in multiversion programming

## Provenance
Read the Rutgers-hosted author-format PDF, including methods, Tables 1–2, statistical test and discussion: https://people.cs.rutgers.edu/~uli/cs673/papers/EvaluationMultiVersionProgramming86.pdf . Found by targeted search for the foundational N-version experiment. Bibliography helper verified the January 1986 journal article; quotations use the PDF's internal page numbers, not journal pagination. Downloaded text: 215e3d35fd863567.txt. The initial reading left full text pending reproduction review; the dated extraction entry below resolves that hold from the document itself.

## Who is behind it
John C. Knight (University of Virginia) and Nancy G. Leveson (UC Irvine), software engineering/safety researchers reporting their own experiment. NASA grant NAG1-242 and a California/Hughes Aircraft MICRO grant partly sponsored it. The paper challenges a widely used reliability assumption; its student sample and single application limit extrapolation.

## Facts
- In tests run May–September 1984, 27 independently developed Pascal versions from two universities received one million shared test inputs: “twenty seven programs” (§2, p.5). Original experiment; all used one requirements specification, with separate acceptance tests. ^f1
- Multiple versions failed on 1,255 of 1,000,000 inputs (0.1255%): “K = 1255” (§5, p.14). Table 2 counts 551 inputs with exactly two failures, 343 with three, 242 with four, 73 with five, 32 with six, 12 with seven and two with eight. These are counts across the 27-version collection, not the failure probability of a particular pair or majority voter. Original 1984 test record, published 1986. ^f2
- The reported test statistic was “100.51” and independence was rejected at 99% confidence (§5, p.14). Six versions had no observed failure, and 23 exceeded 99.9% success (§4/Table 1). Original results; zero observed failures do not prove zero probability. ^f3

## Views
- Knight and Leveson conclude reliability analysis must include dependent errors. Their mechanism is shared difficult input cases and recurring reasoning mistakes, even with separate development; they do not claim that redundancy can never improve reliability (§§7–8). Confidence stated through the statistical test, rather than an industrial failure-rate forecast. ^v1

## Summary
The experiment tested a missile-threat classification program rather than an arbitrary software portfolio. Separate senior/graduate students implemented a common, previously revised requirements specification. They were told not to discuss their programs, used Pascal, received common example cases and a supplied floating-point comparator, and passed separately generated 200-case acceptance tests. Subsequent random tests varied radar reflections and parameters. A separately checked gold program supplied the reference outputs.

Failures were clustered despite high individual success rates. Across the whole collection, 1,255 test inputs caused at least two versions to fail, with as many as eight failures together. This rejects the independence model constructed from the individual observed failure probabilities. It does not provide one universal common-cause factor: dependence belongs to particular versions, outputs and input distributions.

The failure criterion included any discrepancy among 241 required intermediate/final results or an execution exception; only one Boolean launch decision was the ultimate operational output. Thus the headline multiple-failure count is broader than simultaneous wrong launch decisions. The shared specification, language, examples and comparator also mean that independent development here is a specific organizational intervention, not maximal technical diversity. The experiment establishes a counterexample to assuming independence from separate authorship; it does not measure the reliability of present-day certified software or adversarial AI monitors.

## Key numbers
- 27 versions; 1,000,000 test inputs; 1,255 inputs with two or more failures (§2, §5/Table 2; f1–f2).
- Maximum simultaneous failures: eight; 23/27 versions above 99.9% success (§4/Tables 1–2; f2–f3).
- Reported z=100.51, rejecting independence at 99% (§5; f3).

## Methods and limits
- One small, stateless application; student developers; artificial random operational profile; common requirements/language and a gold reference that could itself contain faults.
- Count coincident failure on a demand, not identical source-code bugs, identical wrong output, or all-channel loss. Majority-vote and monitor-gate architectures need their own system-level analysis.
