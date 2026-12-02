---
type: source
kind: paper
title: "Case Law Grounding: Using Precedents to Align Decision-Making for Humans and AI"
author: ["Chen, Quan Ze", "Zhang, Amy Xian"]
issued: 2025-08-03
publisher: "Proceedings of the ACM Collective Intelligence Conference"
link: "http://dx.doi.org/10.1145/3715928.3737487"
doi: "10.1145/3715928.3737487"
arxiv: "2310.07019"
accessed: 2026-10-12
license: "CC BY-SA 4.0 (stated in the paper)"
tier: 3
areas: ["AI policy and governance", "Epistemics and persuasion"]
topics: ["Specifying AI values and constitutions","Law-following AI and legal benchmarks","Automated content moderation and harm labelling","Moderation labels, disagreement and benchmark validity"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Case Law Grounding: Using Precedents to Align Decision-Making for Humans and AI

**Provenance.**
- A paper in the ACM Collective Intelligence Conference (CI 2025, San Diego, 4–6 August 2025). It was first posted to arXiv on 10 October 2023. arXiv v4 (20 June 2025) carries the CI 2025 header and DOI; `bib` gives it as the open version of the proceedings paper.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read v4 in full (main text and Appendix A, with Appendix B prompts skimmed) and checked every quote.
- The dot's draft called its source "ACM Collective Intelligence 2025 / arXiv" with the v4 date. The frontmatter now uses the proceedings record from `bib`.

**Who is behind it.**
- Quan Ze Chen and Amy X. Zhang (University of Washington) work in human-computer interaction and online community governance.
- The authors evaluate a method they designed. The arXiv v4 has no acknowledgements or funding statement.
- The LLM experiments used OpenAI's gpt-4-turbo-preview and text-embedding-3-large (Appendix A.4), so the LLM results are bounded to those models.

## Facts

- Design: two tasks (Reddit comment moderation; 1–5 toxicity rating) across five groups: three subreddits and two demographic rater groups (§4.1, Appendix A.2). Recruitment was "60 participants from Prolific" and 35 participants from Reddit (§4.1.3). Original. ^f1
- Thin cells: Reddit recruitment "resulted in annotations on 3 batches for r/AmItheAsshole, 2 for r/Games, and 1 for r/Coronavirus" (Appendix A.3). Each batch is 10 cases, with a target of three annotators per batch and condition. ^f2
- Headline result: decisions with precedents were "significantly more accurately aligned to ground truth in 4 out of 5 groups". The gains were "16.0–23.3 %-points higher accuracy in the human process, and 20.8–32.9 %points higher with LLMs" (Abstract; §4.2). For r/AmItheAsshole the difference was not significant: +3.3 p.p. for humans (p = 0.721) and +10.6 p.p. for the LLM (p = 0.229) (§4.2). ^f3
- "Ground truth" is past group behaviour, not correctness. Moderation labels are the actual moderation decision applied to each comment. Toxicity labels are the "mean rating for that group rounded to the nearest integer" (Appendix A.1). The toxicity rules "served as the constitution for all groups", while precedents were group-specific (Appendix A.1). ^f4
- Smaller retrieval windows were simulated, not tested on people. Participants and the LLM saw 15 retrieved cases, and smaller windows were derived "by dropping any selected precedents that would fall outside the retrieval window at that size" (Appendix A.4). ^f5
- Binding versus non-binding: when humans used the retrieved cases only as examples, accuracy did not differ significantly from rules in four groups (p = 0.635, 0.360, 0.458, 0.266). In r/AmItheAsshole, examples did beat rules (+20.0 p.p., p = 0.020) (§4.3.2). For the LLM, "non-binding precedents were only evaluated for the human-led process and not the LLM prompting version" (§3.4.2). ^f6

## Views

- **Chen and Zhang: precedents should complement written rules, not replace them.** "constitutional and case-law grounding are suited to different challenges in decision-making". They call for "more case-based approaches around the challenging decision-making tasks like those involved in online community governance or in areas like AI alignment" (§5.2). ^v1
- **The authors: the r/AmItheAsshole outlier may reflect community permissiveness.** They hypothesise that a community tolerant of ambiguity shows smaller differences between rule-based and case-based grounding. They say they lack sufficient results to test this (§5.1). ^v2
