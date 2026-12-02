---
type: source
kind: paper
title: "Does More Advice Help? The Effects of Second Opinions in AI-Assisted Decision Making"
author: ["Lu, Zhuoran", "Wang, Dakuo", "Yin, Ming"]
issued: 2024-04-17
publisher: "Proceedings of the ACM on Human-Computer Interaction"
link: "http://dx.doi.org/10.1145/3653708"
doi: "10.1145/3653708"
arxiv: "2401.07058"
accessed: 2026-10-14
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 3
areas: ["AI security and control"]
topics: ["Human oversight of AI decisions and automation bias"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Does More Advice Help? Optional second opinions in AI-assisted decisions

**Provenance.** A peer-reviewed CSCW-track article in PACM HCI, April 2024, CC BY 4.0; the preprint is arXiv 2401.07058, submitted 13 January 2024. I read the arXiv HTML v1 Experiment 3 sections through `fetch-source` on 2026-10-14. Bib verified through the DOI, because arXiv lookups returned HTTP 429. Found by the escalation reader sub-agent.

**Who is behind it.** HCI researchers at Purdue (Lu, Yin) and Northeastern (Wang). Three pre-registered randomized experiments with online participants; I did not check the recruitment platform.

## Facts

- **Design (Experiment 3).** "336 subjects" did 20 sentiment-classification tasks with AI advice. Treatments let subjects ask for a peer's second opinion; the median time in the experiment "was 186 seconds" (§5.2). Original study, 2024. ^f1
- **Most participants never used the option.** "34.0% of the subjects (31 subjects) in the high agreement treatment and 38.8% of the subjects (44 subjects) in the low agreement treatment solicited second opinions for at least once among the 20 tasks" (§5.2.2). ^f2
- **Effects of offering it.** "Having the option to solicit second opinions still decreases people's overall reliance and over-reliance on the AI model, and increases people's under-reliance on the AI model". Differences in appropriate reliance (accuracy) across treatments were not significant at p = 0.05 (§5.2.1). ^f3
- **Requests barely tracked AI errors.** Subjects asked slightly more often when the AI was wrong (for example 50.63% vs 46.54% in the high-agreement treatment), a difference that "was only marginal ( p = 0.086 )" (§5.2.2). ^f4

## Views

- The authors argue that whether to offer second opinions should be decided "on a case-by-case basis, weighing the potential benefits against the costs" (Discussion). They report active solicitation helping in "some cases" (Abstract). ^v1
