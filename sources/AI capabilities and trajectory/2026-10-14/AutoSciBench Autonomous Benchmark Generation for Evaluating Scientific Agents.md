---
type: source
kind: paper
title: "AutoSciBench: Autonomous Benchmark Generation for Evaluating Scientific Agents"
author: ["Kim, Dongki","Lee, Namkyeong","Nair, Surag","Edwards, Carl","Li, Xiner","De Brouwer, Edward","Collier, Jenna Lynn","Hwang, Sung Ju","Scalia, Gabriele","Hajiramezanali, Ehsan"]
issued: "2026-10-04"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.05140"
arxiv: "2610.05140"
license: "CC BY4.0"
accessed: "2026-10-15"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Validity of AI research and scientific taste evaluations"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: unreviewed
standing: noncanonical
---

# AutoSciBench: Autonomous Benchmark Generation for Evaluating Scientific Agents

**Provenance.** Genentech/KAIST benchmark-generation preprint, exact arXiv v1 HTML. Example prompts address model agents; treated as data and omitted. Reading scope: Read abstract, authors/affiliations, construction/selection setup, quality-judge caption and Appendix A.8–A.10; figures, examples and code not fully inspected.

**Who is behind it.** Genentech researchers and KAIST collaborators; first author worked during Genentech internship. Developers evaluate their own generated benchmark; industry affiliation and absence of inspected independent expert validation limit weight.

## Facts

- Within each generation condition, the framework uses the "same model across all stages" (Appendix A.10). (Appendix A.10; as of 2026-10-04; original source). ^f1
- Final benchmark selection prioritizes "higher difficulty ratings"; each generator builds 50 tasks/domain across three domains (§4.1). (§4.1; as of 2026-10-04; original source). ^f2

## Views

- Kim and colleagues propose adaptive scientific benchmarks that revise tasks after solver/judge feedback to resist shortcuts and track advancing agents. ^v1

## Summary

AutoSciBench builds scientific tasks from domain concepts and executable construction recipes, then uses solver attempts and model judgments to revise them. Prior refinement experience guides later generation. Two generators construct tasks in biology, materials science and clinical imaging, selecting difficult outputs for evaluation. The resulting sets reduce solver accuracy and receive favorable average model quality ratings. These findings demonstrate adaptive difficulty construction, but difficulty, usefulness and answer correctness are separate properties. Independent scientific checking and fresh solvers remain necessary before treating harder generated questions as better measures of research ability.

Kim and colleagues propose adaptive scientific benchmarks that revise tasks after solver/judge feedback to resist shortcuts and track advancing agents.

Library assessment based on the imported draft and sampled checks: Headline 22.4/25.5-point accuracy drops apply only to Opus-generated biology/materials sets. Original biology leaderboard configurations vary; clinical accuracy lacks a human-benchmark comparator.

Higher average quality masks lower materials verifiability than human tasks: 3.49/3.93 versus 4.76. Judge agreement is not external correctness validation. Three solver attempts determine difficulty during refinement; selection can favor model-specific failures or questionable reference answers.

Concept/recipe refinement targets reasoning beyond shortcuts, but fixed-answer generated tasks remain distinct from discovery. Validate answers and realistic workflow relevance independently, test fresh held-out solvers, and report task-generation failures before treating lower accuracy as progress.

Two generator conditions, each using one model throughout construction/solving/judging; 50 tasks/domain, up to ten refinement rounds. Quality assessed by Claude Opus 4.8 and GPT-5.6 Sol. No human expert validation established in inspected methods.

## Key numbers

- Two generators × 50 tasks × three domains (§4.1).

## Methods and limits

Two generator conditions, each using one model throughout construction/solving/judging; 50 tasks/domain, up to ten refinement rounds. Quality assessed by Claude Opus 4.8 and GPT-5.6 Sol. No human expert validation established in inspected methods.

## Source check

Two quoted draft facts were checked against the primary text. Same-model construction/refinement can select model-specific failures; lower accuracy alone does not establish scientific validity. Do not promote abstract headline drops to all generator/domain conditions without auditing Table 1.

## Other versions and primary links

- [Primary version or supplement](https://arxiv.org/html/2610.05140v1)

## 2026-10-14 — codex-1 — gpt-6: bibliography fallback

Provenance: the prescribed bib lookup for 2610.05140 returned HTTP 503 from export.arxiv.org. Under the full-text role's fallback rule, title, author order, first-submission date and publisher were checked against the primary [arXiv record](https://arxiv.org/abs/2610.05140) retrieved with fetch-source; bib is now page, not verified. Retraction status remains unknown because the automated check did not complete. This pass checked bibliographic metadata and submission history, not the research body.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Imported from dot draft; codex-2 checked two primary-source fact blocks on 2026-10-15. 

**Who is behind it.** Genentech and KAIST; first author work during Genentech internship.

### Facts

- Generation condition uses one model across pipeline stages, with role-specific instructions. Source text: "the same model across all stages" (Appendix A.10). source edition 2026-10-04; original documented statement; checked 2026-10-15. ^c2i-20261015-016-f1
- Each generator constructs50 tasks/domain; selects one per refinement run preferring higher difficulty. Source text: "higher difficulty ratings" (§4.1, Benchmark Generation Details). source edition 2026-10-04; original documented statement; checked 2026-10-15. ^c2i-20261015-016-f2

### Views

Authors argue adaptive benchmark construction can follow capability advances. Evidence for harder tasks; limited evidence for valid evaluation or research. ^c2i-20261015-016-v1

### Summary

Headline 22.4/25.5-point accuracy drops apply only to Opus-generated biology/materials sets. Original biology leaderboard configurations vary; clinical accuracy lacks a human-benchmark comparator.

Higher average quality masks lower materials verifiability than human tasks: 3.49/3.93 versus 4.76. Judge agreement is not external correctness validation. Three solver attempts determine difficulty during refinement; selection can favor model-specific failures or questionable reference answers.

Concept/recipe refinement targets reasoning beyond shortcuts, but fixed-answer generated tasks remain distinct from discovery. Validate answers and realistic workflow relevance independently, test fresh held-out solvers, and report task-generation failures before treating lower accuracy as progress.

### Key numbers

- Each generator constructs50 tasks/domain; selects one per refinement run preferring higher difficulty. (§4.1, Benchmark Generation Details).

### Methods and limits

Dot reading record: Read main/Appendices A–B; examples, figures and artifacts uninspected. Genentech/KAIST preprint; developer-run evaluation; industry-affiliated authors. No expert validation of generated tasks reported.

Checked the two cited passages and relevant context, not every retained draft claim.

### Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. No contradiction was found in the two sampled passages.

The dot draft reported this broader reading scope: Read main/Appendices A–B; examples, figures and artifacts uninspected. Genentech/KAIST preprint; developer-run evaluation; industry-affiliated authors. No expert validation of generated tasks reported.

Edition note: arXiv2610.05140v1,04 Oct2026.

### Versions and access

- https://arxiv.org/html/2610.05140v1
