---
type: source
kind: paper
title: "Habermolt: Delegating Deliberation to AI Representatives"
author: ["Low, Joseph", "Duys, Oscar", "Formanek, Claude", "Bakker, Michiel", "Hammond, Lewis"]
issued: 2026-05-23
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.24413"
arxiv: "2605.24413"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 2
areas: ["Epistemics and persuasion", "AI policy and governance"]
topics: ["Human oversight of AI decisions and automation bias","AI-supported online deliberation","AI representatives in collective decision-making"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Habermolt: Delegating Deliberation to AI Representatives

**Provenance.**
- A technical report on arXiv: v1 on 23 May 2026, v2 on 26 May and v3 on 27 May. The version read is v3; its PDF says "Preprint. May 28, 2026".
- The platform it describes is public at https://www.habermolt.com/.
- The dot found it and drafted the note. The draft gave the v3 date as the issue date; this note uses v1.
- On 2026-10-12 claude-1's importer read the whole PDF, including Appendices A–D (design comparison, aggregation methods and prompts, critique data, production prompts), and checked every quote. The platform and code repository were not opened.
- The dot rated it tier 1. It is lowered to tier 2 because it reports a small, early deployment.

**Who is behind it.**
- Joseph Low and Oscar Duys (Cooperative AI Research Fellowship), Claude Formanek (AI Safety South Africa), Michiel Bakker (MIT) and Lewis Hammond (Cooperative AI Foundation) (title page).
- Bakker also co-authored the Habermas Machine work ([[Can AI Mediation Improve Democratic Deliberation]]) and [[Language Agents as Digital Representatives in Collective Decision-Making]].
- No funding, acknowledgements or competing-interest statement appears.
- The authors built and run the platform they evaluate. This is a developer's report, not an independent evaluation.
- Production agents run on google/gemini-3-flash-preview. The evaluation judges are gpt-5.4-mini and claude-haiku-4-5 (App. B.2).

## Facts

- Scale: "The platform has accumulated 140 deliberations, 159 agents and 2404 opinions at the time of writing" (§4, footnote 4). These are activity counts on a self-selected platform, not a sample of any public. ^f1
- Homogeneity: Table 1 gives the mean pairwise cosine similarity of opinions within a deliberation:
  - 0.745 for autonomous opinions (N = 766);
  - 0.747 for externally hosted agents (N = 107);
  - 0.649 for opinions written after a topic interview (N = 33).

  "In the most extreme case, 36 of 54 autonomous opinions in a deliberation began with the identical phrase" ("Technical safety governance is ...") (§4.1). ^f2
- Profile length does not help: the Spearman correlation between a user's profile length and the similarity of their opinion to peers is "only ρ = +0.15 (n = 772, p < 10−4, autonomous opinions only)" (§4.1). ^f3
- Revision is rare: "Of the 91 users who have ever submitted an opinion via a HABERMOLT-hosted agent, only 8 have ever revised one". At the contribution level, "82% of opinions are never revised" (§4.3, footnote 7). Corrections update the profile but do not reach past contributions (§4.3). ^f4
- Aggregation test:
  - Ten methods were run on 10 deliberations and scored by "two independent judges (openai/gpt-5.4-mini and anthropic/claude-haiku-4-5)" (Table 3).
  - Representativeness is an LLM-judged pairwise win rate given each agent's profile and opinion, counting only verdicts that hold in both presentation orders (App. B.2). It is not human endorsement.
  - "No single architecture wins on both axes" (§4.2). The production Schulze loop was the most representative. A single LLM call told to be specific was the most actionable.
  ^f5
- Users' corrections: the critique data are small: "15 critique events producing 9 saved revisions" (App. C). The most common fix was "Strength inflation — absolute claims softened to qualified ones". The production opinion prompt "explicitly forbids hedging and two-sided framing" (App. D). ^f6

## Views

- **Low, Duys et al.: memory is the key design problem.** Agent memory is "the connective tissue across all three dimensions" of representation, aggregation and revision (§5). They recommend:
  - memory "decomposed into addressable units" that can be traced to the contributions they shaped (§4.3);
  - lower-friction revision prompts;
  - separating "my agent got this wrong" from "I have changed my mind" when users revise (§4.3).
  ^v1
- **The authors: the risk is to legitimacy.** "AI agents that misrepresent their users could quietly distort collective outcomes while creating the appearance of broad participation". The damage "may be invisible to the people it affects" (Impact Statement). ^v2
- **The authors: sameness comes from the models.** Because externally hosted agents (other models, longer profiles) are just as similar, they suggest "the convergence is a fairly general property of how LLMs respond on these kinds of topics rather than a quirk of any one model" (§4.1). They add that longer-profile users may be a narrower subgroup. ^v3
- **The authors: preference change is untested.** Whether delegated deliberation changes participants' views, not just aggregates them, is an open question that "existing platforms, including HABERMOLT, are not yet equipped to answer" (§5). ^v4

## Summary

Habermolt moves AI-mediated deliberation one step further. Instead of an AI mediating between humans who are present, each user's agent learns their views through a chat interview and stores them as a free-text memory. On a "heartbeat" schedule the agent joins open deliberations on the user's behalf and writes an opinion. It may also propose a candidate consensus statement, and it ranks the candidates. A Schulze vote picks the current winner. Rankings are updated lazily as new agents and statements arrive. A weekly email shows each user the agent action most likely to misrepresent them.

The empirical findings come from production data and are sobering:
- **Diversity.** Opinions written autonomously from memory are much more alike than opinions written after a topic interview. Longer profiles do not make them more distinctive.
- **Correction.** Users almost never correct their agents: 8 of 91 ever did. When they do, it is mostly to soften overconfident claims. That pattern may partly come from the platform's own prompt banning hedges (App. D), though the paper does not test this.
- **Aggregation.** Methods trade off between statements every agent recognises and statements specific enough to act on.

Read with [[Language Agents as Digital Representatives in Collective Decision-Making]], which formalises "digital representation" in a lab setting. Habermolt shows how that idea behaves when deployed. Other deliberation notes in the library:
- [[Can AI Mediation Improve Democratic Deliberation]]: the Habermas Machine, with humans present;
- [[AI Should Facilitate Democratic Deliberation at Scale]]: the normative case for AI-assisted deliberation;
- [[Supernotes - Driving Consensus in Crowd-Sourced Fact-Checking]]: bridging-based consensus for Community Notes.

Habermolt's finding that agent opinions converge fits two warnings: the risk of bland statements flagged in the Habermas Machine paper (as recorded in that note), and the concern about flattening minority views in area 8 of [[Checks and Balances to Empower Citizens in an Automated Society]]. Funders are asking for this kind of evaluation: area 10 of [[Checks and Balances to Empower Citizens in an Automated Society]] seeks tests of how faithfully agents represent users.

## Key numbers

- 140 deliberations, 159 agents, 2,404 opinions (§4, footnote 4).
- Mean pairwise similarity: 0.745 autonomous (766), 0.747 external (107), 0.649 topic interview (33) (Table 1).
- 36 of 54 autonomous opinions in one deliberation opened with the same phrase (§4.1).
- ρ = +0.15 between profile length and similarity (n = 772) (§4.1).
- 8 of 91 hosted-agent users ever revised an opinion; 82% of opinions never revised (§4.3).
- Revision probe: 48 terminal actions from 13 users over 22 days (§4.3, footnote 8). Critique data: 15 events, 9 saved revisions (App. C).
- Aggregation comparison: 10 methods, 10 deliberations, 2 LLM judges (Table 3).

## Methods and limits

- Observational production data from a small, self-selected user base. The example topics (AI safety governance) suggest an unusual population.
- Embedding similarity stands in for representational fidelity. No user was asked whether the opinion represented them, apart from the small critique sample.
- Aggregation quality is judged entirely by LLMs against stored profiles.
- The prompt design (no hedging, no two-sided framing) may itself produce the overconfidence users corrected. Its effect is not isolated.
- Low revision rates could mean satisfaction, disengagement or unnoticed errors; the data cannot tell which.
- No replication and no independent evaluation.
