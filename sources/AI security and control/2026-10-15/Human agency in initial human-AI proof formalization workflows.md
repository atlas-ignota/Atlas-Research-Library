---
type: source
kind: paper
title: "Human agency in initial human-AI proof formalization workflows"
author: ["Collins, Katherine M.", "Frieder, Simon", "Bayer, Jonas", "Loader, Jacob", "Lim, Jeck", "Song, Peiyang", "Zaiser, Fabian", "Zhou, Lexin", "Li, Shanda", "Looi, Sam", "Tenenbaum, Joshua B.", "Bhatt, Umang", "Weller, Adrian", "Hernandez-Orallo, Jose", "Freer, Cameron E.", "Chen, Valerie", "Sucholutsky, Ilia"]
issued: 2026-06-02
publisher: "arXiv"
arxiv: "2606.04273"
link: "http://arxiv.org/abs/2606.04273"
accessed: 2026-10-15
license: "CC BY 4.0"
tier: 1
areas: ["AI security and control"]
topics: ["AI-assisted proof generation and specification validation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Human agency in initial human-AI proof formalization workflows

## Provenance

Found in a final search for controlled proof-assistance trials. Read the helper's [v2 PDF](https://arxiv.org/pdf/2606.04273v2), Results/Figure3 and Methods, especially User Study and Analysis Methodology. arXiv dates v2 August7,2026; the PDF's title page says August11. v1 was titled Characterizing initial human-AI proof formalization workflows. The bibliography helper matches v2's title and records the initial June2 issue date.

## Who is behind it

MIT, Cambridge, Princeton, Oxford, Caltech, Carnegie Mellon, Universitat Politècnica de València and NYU authors with mathematics, formalization and human-AI research expertise. Support includes NSF, Cambridge Trust, Turing/Leverhulme, AFOSR, ONR and Schmidt AI2050. Tool researchers study several freely chosen tools, rather than one product. One participant joined the author team after participating; author graders assessed correctness.

## Facts

- "Seven participants" completed six problems each, three with AI access and three without (Results, p.6). The study ran May26–August11,2025; tool-condition order was randomly assigned across two weeks (Methods, p.10). Original experiment reported in v2, August2026. ^f1
- The reported effect on judged correctness is "0.30" probability points, 95% CI [0.10,0.50], p=0.003, over 42 trials (Results, p.6). This is approximately thirty percentage points, not thirty percent relative improvement. Original crossed participant/problem mixed-effects analysis, v2 August2026. ^f2
- Tool access had "no significant effect" on time: estimate 6.61 minutes, 95% CI [−43.62,56.83], p=0.797; 41 timed trials (Results, p.6). Time comes from recorded sessions; one timestamp is missing. Original measurement reported in v2 August2026, not proof of equal completion time. ^f3
- Correctness uses "one grader" per problem, selected from three experienced Lean users on the author team (Analysis Methodology, p.10); both statement and proof must be judged correct. Authors acknowledge subjectivity. Original grading protocol, v2 August2026. ^f4

## Views

- Collins and colleagues recommend studying human control and actual multi-tool workflows alongside capability benchmarks. They interpret the study as early evidence of useful assistance, while observing that people often retain strategy and selectively accept suggestions (Results and Discussion). ^v1

## Summary

This fills an important narrow gap: a controlled human-AI formalization study exists. It tests the same participants under both conditions with randomized condition order and task groups matched by difficulty. It measures full recorded time on the assigned mathematical formalization and judges statement as well as proof correctness. Higher judged accuracy appears without a statistically resolved time benefit.

It does not establish cheaper maintained systems verification. Participants formalize supplied informal mathematics and proofs; they do not discover the proof, maintain a production system or elicit a consequential software contract. The no-tool condition also excludes ordinary external search, while the assisted condition allows assorted AI resources. The treatment therefore concerns broader tool access, not one isolated model intervention. Small samples and wide time intervals leave substantial uncertainty. The separate 31-person preference survey is not the experimental sample.

## Key numbers

- Results p.6: seven people; 42 correctness and 41 timing observations; +0.30 correctness probability, CI [0.10,0.50]; time estimate +6.61 minutes, CI [−43.62,56.83] (f1–f3).
- Methods p.10: eight initially completed the study; one excluded for recording failure; three beginners and four advanced/expert Lean users.

## Methods and limits

Two-week within-participant comparison; one task group per week. Models/tools reflect the May–August2025 study window despite publication in2026. Author judgment, one grader per problem, small participant/problem sample and missing video information limit inference. No upstream acceptance or production-defect measurement.
