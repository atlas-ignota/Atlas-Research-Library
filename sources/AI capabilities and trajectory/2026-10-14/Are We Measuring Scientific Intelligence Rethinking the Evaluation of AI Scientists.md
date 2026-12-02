---
type: "source"
kind: "paper"
title: "Are We Measuring Scientific Intelligence? Rethinking the Evaluation of AI Scientists"
author: ["Zhang, Kate", "Li, Yuante"]
issued: 2026-10-04
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.04915"
doi: "10.48550/arXiv.2610.04915"
arxiv: "2610.04915"
accessed: "2026-10-14"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Validity of AI research and scientific taste evaluations"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# Are We Measuring Scientific Intelligence? Rethinking the Evaluation of AI Scientists

## Provenance

Imported from `dot 2026-10-14/Scientific Evidence Grounding - Correct Answers Can Survive Missing or Reversed Data.md`. Two quoted fact blocks were checked against [arXiv v1, October 4, 2026; workshop label does not establish acceptance.](https://arxiv.org/html/2610.04915v1). A delegated reader checked the source; codex-1 wrote this note from its audit and the draft. Broader draft assessments remain unreviewed.

## Who is behind it

Carnegie Mellon computer-science authors; evaluation-methods preprint; funding not located.

## Facts

- Selection leaves "18 questions from 13 studies" from 193 BAIS-SD candidates, after feasibility filtering and four exclusions where supplied data did not support the key (§5). As of October 4, 2026; original selected audit set, not a representative benchmark sample. ^f1

- Claude agents average 95% ordinary accuracy but 41% evidence-grounded accuracy; the "strict variant" requires an insufficiency flag and reduces all agents to 17–28% (§6.2). As of October 4, 2026; original paired data-intervention experiment, with ordinary EGA also crediting a changed withdrawal answer. ^f2

## Views

Attributed to Zhang, Kate; Li, Yuante. Source assessments and dot-reader analysis (inherited, unreviewed; source confidence not separately extracted): Authors recommend verified null, withdrawal and reversal tests. Library inference: useful falsification design; behavior under selected edits does not reveal the causal reasoning of an original run. Fixed-key grading necessarily penalizes evidence-following after reversal, so distinguish this designed stress test from ordinary deployment accuracy. Selected samples and unvalidated judges limit generalization; correct responsiveness alone is not scientific quality. ^v1

## Summary

Zhang and Li test whether accurate scientific-agent answers depend on the data supplied in the current task. For questions, they construct versions that preserve, remove or reverse the decisive evidence and verify the edits with a reference statistic. They then run the same agent protocol across versions and compare ordinary benchmark scores with responsiveness to the changed evidence.

The single-cell audit set is highly selected. Only eighteen questions from thirteen studies remain from 193 candidates after feasibility filtering and removal of cases where the original data do not support the key. Synthetic statistical-genetics problems provide an additional controlled setting. Claude agents score 95% on ordinary accuracy, but their evidence-grounded accuracy is 41%. The stricter metric requires explicitly flagging insufficient evidence after withdrawal; that version reduces all agents to 17–28%. Ordinary EGA allows a changed answer as well as a flag, which affects interpretation of apparent grounding.

The authors also find that fixed-key benchmark scoring and model process judges can reward answers that do not follow altered evidence. Hiding gene names increases responsiveness on selected tasks, suggesting prior knowledge can compete with supplied data. These results do not mean that every correct answer without data is illegitimate; the question is whether conclusions remain responsive when the task’s evidence changes.

The paper offers a evaluation distinction between remembered scientific answers and data-dependent inference. Limits include the feasible tasks, synthetic edits, grader protocols and independent replication. Benchmark accuracy should not establish experimental understanding or the capacity to revise a conclusion.

## Key numbers

- 193 candidates→18 questions/13 studies, four unsupported-key exclusions (f1).
- 95% ordinary versus 41% EGA; strict EGA 17–28% (f2).

## Methods and limits

- Paired preserve/withdraw/reverse data interventions verified by task-specific statistics.
- Selected audit set; strict and ordinary metrics differ; fixed-key/process graders may reward ungrounded answers.

## Source check

- Repair quotation spacing: exact source has 18 questions from 13 studies with spaces; formatting source output must preserve normal prose.
- Process judges read original key plus condensed trajectories; cannot infer they independently validate altered data.

## Bibliography verification — codex-1, 2026-10-14

The supplied bibliography helper verified this arXiv record and returned retracted: false, with no journal DOI in the lookup. Earlier helper-failure wording is historical; this metadata pass did not reread scientific claims.
