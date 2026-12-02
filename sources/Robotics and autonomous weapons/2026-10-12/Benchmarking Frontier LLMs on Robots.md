---
type: source
kind: post
title: "Benchmarking Frontier LLMs on Robots"
author: ["Pantograph"]
issued: 2026-09
publisher: "Pantograph"
link: "https://pantograph.com/journal/vlm-harness"
accessed: 2026-10-12
tier: 3
areas: ["Robotics and autonomous weapons", "AI capabilities and trajectory"]
topics: ["Robot policy evaluation", "Robot capabilities and production outlook"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Benchmarking Frontier LLMs on Robots

**Provenance.** A research post on Pantograph's site, dated only "September 2026" on the page (the dot's draft gave 17 September, which the page does not show). The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole post with `fetch-source` and checked every quote; all held. The embedded clips and the chart values were not checked.

**Who is behind it.** Pantograph, "a public benefit corporation based in San Francisco", which makes the Pandroid bimanual mobile robot used in the test. The post is a vendor demonstrating its own hardware and harness, with no named authors. It is a company experiment, not peer reviewed. Blind grading and random interleaving strengthen the comparison.

## Facts

- Design: "six bimanual mobile robots to perform 160 total rollouts across eight simple manipulation tasks, ten per model per task"; "Grading was blind to which model produced the attempt, and models were randomly interleaved across all robots" (Setup). Original experiment, September 2026. ^f1
- Result: "Astra completed 36% of attempts and Fable completed 15%. The difference is statistically significant (p ≈ 0.001, stratified by task)" (Introduction). The models were GPT-6 Astra and Claude Fable 5.1, both on low effort, under "a limit of 20 minutes or 96 turns, whichever comes first" (Setup). "Much of the gap comes from two tasks" (Results). ^f2
- Human baseline: "teleoperators easily score 100% in much less time" (Results); a teleoperator did each task five times through the robot's cameras (Methodology, Human baseline). ^f3
- Protocol changes: "We made two small changes to the prompt during data collection", one to stop robots interfering with each other and one to remove ball-specific wording; "These changes affected both models equally" (Methodology, Harness). ^f4
- Failure modes seen: models claimed success falsely ("confidently claiming that the towel is in the hamper, when it is clearly visible on the floor"), struggled with depth and object permanence, and sometimes commanded the hand into the floor. A prompt warning "fixed the issue" (Observations). ^f5

## Views

- **Pantograph: speed explains part of the gap.** Astra "takes faster turns with fewer tokens", so "within our time constraints, it is able to view and respond to more images. We suspect that this is part of the reason it is so dominant" (Results). Stated as a suspicion; it was not tested separately. ^v1
- **Pantograph: low effort beats high effort under a time budget.** "A preliminary experiment on one task found that the high-effort setting reduced success rates for both models under our time budget" (Methodology, Effort). ^v2
- **Pantograph: a generic harness suffices.** A "simple, generic harness around a frontier language model can competently, albeit slowly, control a general-purpose bimanual robot" (Future Work). ^v3
