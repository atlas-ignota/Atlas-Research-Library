---
type: source
kind: paper
title: "Offloading Score: Measuring AI Reliance Through Counterfactual Workflows"
author: ["Padmakumar, Vishakh", "Ibrahim, Lujain", "Wang, Zora Zhiruo", "Wang, Jennifer", "Liao, Q. Vera", "Yang, Diyi"]
issued: 2026-05-28
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.29392"
arxiv: "2605.29392"
accessed: 2026-10-12
license: "arXiv non-exclusive distribution licence"
tier: 3
areas: ["Epistemics and persuasion"]
topics: ["Measuring human-AI complementarity"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Offloading Score: Measuring AI Reliance Through Counterfactual Workflows

**Provenance.**
- An arXiv preprint, v1 posted 28 May 2026 (cs.SE), with the arXiv comment "Preprint".
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the main text (§§1–6), the acknowledgments, Appendix A (limitations) and Appendix B (workflow induction), and checked every quote.
- The remaining appendices and the released code were not read.

**Who is behind it.**
- The authors are Vishakh Padmakumar, Jennifer Wang and Diyi Yang (Stanford), Lujain Ibrahim (Oxford), Zora Zhiruo Wang (Carnegie Mellon) and Q. Vera Liao (Michigan). They are HCI and NLP researchers.
- Padmakumar, Wang and Yang also co-wrote the SALT Lab's study of Claude usage, [[Human-AI Collaboration at Scale - Task Criticality, Agency, and Friction across 250,000 Conversations]], which adapts this paper's taxonomy of how users engage with output.
- Funding: "This work was supported by an HAI grant, DSO lab, Open Philanthropy, Schmidt Sciences, a grant under the NSF CAREER IIS-2247357, ONR N00014-23-1-2420, and ONR N00014-24-1-2532."
- The authors propose a metric and also do the validation of it.

## Facts

- **Definition.** A recorder captures the user's clicks, keystrokes and screenshots, and a workflow-induction pipeline (gpt-5.1, Appendix B) turns them into steps. gpt-5.2 then marks the AI-assisted steps and, for each one, writes a human-only alternative (§4.4), "representing how an average user would have completed the same sub-goal without access to the tool" (§3.2). The score is the fraction of these counterfactual steps that the tool saved. It is an estimate against a generic user, not a measure of this user's effort or ability. ^f1
- **Validation study.** Forty U.S. Upwork freelancers built web apps under a 1-hour or a 4-hour limit: "Each task is completed by 5 participants per condition, resulting in n = 20 participants per condition" (§4.1). The offloading score was higher under time pressure, "on average 0.451 vs. 0.308, p = 0.018" (§1). The baselines, "fraction of AI-code retained (0.152 vs 0.052, p = 0.072) and self-reported cognitive load (3.63 vs. 3.56, p = 0.881)", did not separate the conditions at the 5% level (§1). The abstract describes the gap as "+43%", but these means imply about +46%. ^f2
- **Link with understanding.** Across all users, the correlation between offloading score and system recall was −0.145 (§5.1). After excluding an outlier cluster ("30% of users"), it "increases to −0.440" (§5.1). Recall was scored by "an LLM-as-judge against the reference implementation", using gpt-5.2 (§5). The stronger association therefore holds only after a post hoc exclusion. ^f3
- **Intrinsic checks.** Human raters judged "over 85% of sampled counterfactual steps rated plausible" (§3.3). The score also responded in the expected direction when AI-assisted steps were removed (§3.3). ^f4
- **Authors' limitation.** "we validate offloading score against a single reference variable, time pressure" (Appendix A). The study involved 40 people and programming tasks only. ^f5

## Views

- **Padmakumar et al.: a better reliance measure.** "Offloading Score captures variation in reliance under time pressure better than baseline measures" (§1). They propose it could serve "as a signal for training agents that actively mitigate overreliance" (§6). That one metric reached significance and another did not is not by itself a significant difference between the metrics; the paper also reports correlations with condition (r = 0.37 against 0.17 for the best baseline, §4.5). ^v1
- **The authors: appropriate reliance depends on the goal.** "such normative judgments have to be made based on the user goal" (§5). Five of the 11 high-reliance, high-recall users said they used the tool for features they could not build themselves. For such learning use, "high reliance is often still appropriate for desirable outcomes" (§5.1). ^v2
