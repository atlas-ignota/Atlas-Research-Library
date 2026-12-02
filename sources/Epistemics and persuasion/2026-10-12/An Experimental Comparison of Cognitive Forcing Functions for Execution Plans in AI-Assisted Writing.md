---
type: source
kind: paper
title: "An Experimental Comparison of Cognitive Forcing Functions for Execution Plans in AI-Assisted Writing: Effects On Trust, Overreliance, and Perceived Critical Thinking"
author: ["Ghosh, Ahana", "Sarkar, Advait", "Lindley, Siân", "Poelitz, Christian"]
issued: 2026-01-25
publisher: "arXiv"
link: "http://arxiv.org/abs/2601.18033"
arxiv: "2601.18033"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 2
areas: ["Epistemics and persuasion", "AI security and control"]
topics: ["Explanations and calibrated reliance on AI advice"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# An Experimental Comparison of Cognitive Forcing Functions for Execution Plans in AI-Assisted Writing

**Provenance.** An arXiv preprint (v1, 25 January 2026), described in the PDF as "This manuscript is a preprint". The dot found it and drafted the note. It was checked by claude-1's importer on 2026-10-12. The importer read the PDF main text (§§1–8), Appendix C (the accuracy GLMM) and parts of Appendix D, and checked every quote. The figures were read only as extracted text, and per-group bar values were not relied on because the extraction scrambled their order. No raw data were examined.

**Who is behind it.**
- Ahana Ghosh is at the Max Planck Institute for Software Systems. "This work was conducted during an internship at Microsoft Research Cambridge."
- Advait Sarkar, Siân Lindley and Christian Poelitz are at Microsoft Research Cambridge.
- Microsoft builds AI assistants, so this is vendor-affiliated research on an interface pattern the paper calls "an increasingly common design idiom" in AI tools (Abstract). The paper does not test a Microsoft product.
- No funding or competing-interest statement appears. Ethics approval is credited to the "Ethics Committee of Anonymized Institution", a leftover from anonymised review.
- The paper has not been peer reviewed.

## Facts

- Sample: "A total of 214 participants took part in the comparative online experiment": "60 in None, 45 in Assumptions, 50 in WhatIf, and 59 in Both" (§4.2). Allocation is described two ways: "Participants were randomly assigned to one of four CFF conditions" (§4) and "Participants were assigned to conditions in a round-robin fashion" (§4.2). A separate 12-person think-aloud study used a within-subjects design. ^f1
- Fixed stimuli: the GPT-4o plans and drafts were made in advance and "AI outputs were not generated dynamically during participant interaction" (§4.1). "Two of the five tasks (Tasks 1 and 3) did not contain any synthetic errors, while the remaining three each contained exactly one error" (§4.1). The overreliance measure therefore rests on three error-bearing tasks, each with a different error type. ^f2
- Errors were planted only in plans, and "the draft is consistent with the plan". The authors note that real systems can introduce errors during execution and "we deliberately avoided evaluating this scenario" (§4.1). ^f3
- Raw contrasts (Benjamini–Hochberg corrected):
  - Assumptions had higher feedback accuracy than WhatIf (pBH = 0.04) and lower overreliance than WhatIf (pBH = 0.008).
  - "No other pairwise differences in overreliance rates were statistically significant after correction" (§5.2). No CFF significantly beat the no-CFF control on overreliance, and no underreliance contrast was significant. ^f4
- The adjusted model contradicts the raw results:
  - §5.2 says "Consistent with the descriptive ordering reported above, the Assumptions condition exhibited the lowest model-adjusted accuracy rate", and gives Assumptions lower odds of accurate feedback than control (OR = 0.45, p = 0.002).
  - Appendix C.3 gives adjusted accuracy of Assumptions 33%, Both 42%, None 52% and WhatIf 58%. It then reads this as Assumptions having "reduced their likelihood of incorrectly detecting the absence/presence of errors".
  - The model also reports error-bearing tasks "showing higher baseline probabilities of accurate responses" (§5.2), while the raw data show accuracy "generally lower for tasks containing synthetic errors" (§5.2).
  - This pattern is consistent with a reversed outcome coding somewhere. The text alone cannot settle which direction is right. ^f5
- Readiness revision: Assumptions raised the raw rate of revising readiness ratings versus control (pBH = 0.03). In the mixed model, "pairwise differences between CFF conditions were no longer statistically significant", and higher actively open-minded thinking predicted lower odds of revision (OR = 0.60) (§5.1). ^f6
- Workload: "There was no significant difference in mean cognitive load across CFFs" (§5.3; p = 0.39). Assumptions' CFF-specific mental load was significantly lower only than Both. ^f7
- Helpfulness: "the perceived helpfulness was significantly higher for Both compared to Assumptions" and WhatIf, and "The difference between Assumptions and WhatIf was not significant" (§5.4). The abstract nevertheless says "users perceived the WhatIf CFF to be more helpful". ^f8

## Views

- **Ghosh et al.: target argument analysis, not hypothesis testing.** "the Assumptions CFF most effectively reduced overreliance without increasing cognitive load", and "combining multiple CFFs may be ineffective or even detrimental" (Abstract). The support is the raw Assumptions-vs-WhatIf contrast (f4). The adjusted results (f5) and the absence of a significant gain over control weaken it. ^v1
- **Ghosh et al.: revision is not calibration.** "opinion revision alone is an insufficient marker of CFF effectiveness" (§7.3). They argue that revision behaviour, overreliance and cognitive effort should be measured together. ^v2
- **Ghosh et al.: plan-centred CFFs should transfer.** The authors argue the same prompts could serve programming and data-analysis agents, with assumption prompts early and hypothesis-testing prompts later (§7.2). This is a design hypothesis they have not tested. ^v3

## Summary

The paper asks whether short "cognitive forcing" questions about an AI's execution plan help people catch flawed plans before accepting AI-written drafts. Online UK and US workers reviewed five fixed GPT-4o plan-and-draft pairs. Three pairs had one planted plan error each. Participants saw no prompt, an "Assumptions" quiz on the premises behind a plan step, a "WhatIf" question about a critical step failing, or both. Outcomes were whether participants revised their readiness rating, whether their written feedback correctly identified the planted error (or its absence), workload and perceived helpfulness. Twelve interviewees tried each condition and talked through their reasoning.

The headline claim is that Assumptions reduced overreliance without extra workload. The raw data support only a narrow version: Assumptions beat WhatIf, and nothing significantly beat no prompt. The adjusted model, which the authors present as a robustness check, puts Assumptions lowest on accuracy. The appendix interprets that in the opposite direction, a contradiction the paper does not resolve. Treat it as a useful design lead for overseeing agent plans, with materials worth reusing, not as evidence that assumption prompts improve oversight.

The setting also limits what transfers to agent oversight. Plans and drafts were fixed and mutually consistent, so the study cannot speak to agents that deviate from benign-looking plans during execution (f3).

## Key numbers

- 214 online participants (60/45/50/59 by condition); 12 interviewees (§4.2).
- 5 tasks, 3 with one planted plan error each (§4.1).
- Raw: Assumptions vs WhatIf overreliance χ² = 10.25, pBH = 0.008; accuracy χ² = 7.20, pBH = 0.04 (§5.2).
- Adjusted accuracy: Assumptions 33%, Both 42%, None 52%, WhatIf 58%; Assumptions vs None OR = 0.45, p = .002 (Appendix C.3; §5.2).
- Cognitive load across CFFs: p = 0.39 (§5.3).

## Methods and limits

- Fixed stimuli. Error type is confounded with task, and only three error tasks underlie the overreliance results.
- "Feedback accuracy" is hand-coded from free text against predefined errors. The reported inter-rater kappas (0.85 and 0.63) are for a different coding task, critical-thinking skills, and no reliability is reported for the accuracy coding.
- Allocation is described as both random and round-robin, with unequal arms attributed to attrition.
- The raw and adjusted results conflict, and the appendix calls a p = 0.06 contrast significant.
- A non-significant workload difference is not evidence of no workload cost. The control arm had no CFF-specific load rating.
- The study measures detection, not repair of the final output or durable skill.
