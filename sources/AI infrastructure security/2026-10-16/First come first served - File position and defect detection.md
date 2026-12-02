---
type: "source"
kind: "paper"
title: "First come first served: the impact of file position on code review"
author: ["Fregnan, Enrico", "Braz, Larissa", "D'Ambros, Marco", "Çalıklı, Gül", "Bacchelli, Alberto"]
issued: "2022-11-07"
publisher: "Proceedings of the 30th ACM Joint European Software Engineering Conference and Symposium on the Foundations of Software Engineering"
link: "https://doi.org/10.1145/3540250.3549177"
doi: "10.1145/3540250.3549177"
arxiv: "2208.04259"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Human security review, rare threats and warning decisions"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# First come first served: the impact of file position on code review

**Provenance.** General code-defect comparison found through security-review citations. Read [accepted manuscript](https://eprints.gla.ac.uk/273443/3/273443.pdf), same work as arXiv2208.04259; DOI verified. Reader checked Tables4–5 in page-specific layout, parent checked timing/result excerpts. Conference pp.483–494; section locations below follow author manuscript.

**Who is behind it.** Zurich, Glasgow and USI/CodeLounge researchers, SNSF support. Randomized file order in a volunteer developer experiment; accompanying real-project comment data answer a different question.

## Facts

- 106 valid participants reviewed five Java files,44–63 lines each, with "two unrelated software defects" (§3.3). Every review is defective; two of five files contain a planted target (40% file-level prevalence). Functional defects, not security vulnerabilities. Original2022 experiment. ^f1
- A boundary-condition bug was found 34/56 times in the first file versus 18/50 in the last (Table 5): "Corner Case". Derived misses 39.3% versus 64.0%. The other missing-break defect showed no significant position effect. Original 2022 results; row/column layout checked on the table's PDF page, not digitized from a chart. ^f2
- File-visible time averaged "8.58 minutes" first versus6.09 last (§4.2.2), excluding self-reported interruptions over10minutes. This measures file visibility, not active attention or total review duration. Original2022 analysis. ^f3

## Views

- Fregnan and colleagues infer that presentation order directs attention and can affect defect discovery. The effect differs by defect; putting suspicious files first is an implication, not a demonstrated operational screening intervention. ^v1

## Summary

Order affects detection of one planted functional flaw within a short multi-file review. Reviewers spend less time with later files. This supplies an attention-allocation mechanism relevant to long AI action traces, but cannot calibrate malicious-intent detection or a rare-event queue. The study's219,476 pull-request observational companion measures comments, which should not be substituted for missed-defect recall.

## Key numbers

- Boundary-condition misses39.3% first/64.0% last;106 reviews (Table5).
- First/last file visibility8.58/6.09 minutes (§4.2.2).

## Methods and limits

372 arrivals reduced to106 valid participants; nonserious short reviews without remarks excluded. Only two planted defects, each review positive. File order and defect type interact; no rotation, prevalence manipulation or adversarial concealment. Overall review-time median was not reported.
