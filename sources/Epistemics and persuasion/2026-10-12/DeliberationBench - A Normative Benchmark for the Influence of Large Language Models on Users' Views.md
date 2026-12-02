---
type: source
kind: paper
title: "DeliberationBench: A Normative Benchmark for the Influence of Large Language Models on Users' Views"
author: ["Hewitt, Luke", "Dale, Maximilian Kroner", "de Font-Reaulx, Paul"]
issued: 2026-02-22
publisher: "arXiv"
link: "http://arxiv.org/abs/2603.10018"
arxiv: "2603.10018"
accessed: 2026-10-12
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Collective epistemics interventions"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# DeliberationBench: A Normative Benchmark for the Influence of Large Language Models on Users' Views

**Provenance.** An arXiv preprint whose PDF is headed "Accepted to IASEAI'26". `bib` gives 22 February 2026 as the issued date, although the identifier has a March prefix. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the PDF (main text, supplement topic justification and the 65 proposals) and checked every quote. Page numbers are the PDF's. Code and data are at github.com/insperatum/deliberationbench; they were not run, and the preregistration was not opened.

**Who is behind it.**
- Luke Hewitt (Stanford), Maximilian Kroner Dale (Oxford) and Paul de Font-Reaulx (Michigan), contributing equally. Hewitt is also a co-author of the AISI-led persuasion studies, including [[AI systems out-persuade expert humans]].
- "This work was supported by the Future of Life Foundation, by a grant from the Institute for Humane Studies (grant no. IHS019775), and by a joint grant from the Cosmos Institute and FIRE foundation" (p. 2, footnote). No competing-interest statement appears.
- The benchmark is the authors' own normative proposal. They have an interest in its adoption, and the choice of deliberative polls as the standard is a value judgment they argue for rather than a finding.

## Facts

- Scale: a "preregistered randomized experiment in which 4,088 U.S. participants discussed 65 policy proposals with six frontier LLMs" (Abstract, p. 1). The models were GPT-5, Gemini 2.5 Flash, Claude Sonnet 4, Grok 4, Llama 4 Scout and DeepSeek V3.1; model, 12 topics and treatment were crossed, "yielding a total of 144 experimental cells" (§3.2, pp. 5–6). Original study. ^f1
- Control: participants were assigned to discussion with "75% probability" and controls talked about "travel—a neutral and unrelated topic" (§3.2, p. 6). The control rules out the effect of chatting with an AI as such, not of an alternative way of learning about the topic. ^f2
- Benchmark data: "four of the largest U.S.-based Deliberative Polls conducted by the Deliberative Democracy Lab between 2019 and 2023" (§3.1, p. 4). Six of the 12 topics come from the 2023 Meta Community Forum on generative AI chatbots (Table 1, p. 5). Repeats the Lab's earlier poll results. ^f3
- Engagement: treatment conversations "lasted an average of 10 minutes with participants sending an average of 6.6 messages" (§4, p. 6). ^f4
- Main result: shifts after AI discussion were associated with deliberative-poll shifts, "significant for both the America in One Room questions (p = 0.02) and the Meta Community Forum questions (p = 0.01)". In the control group there was "no evidence of an association" (p = 0.46 and 0.26) (§4, p. 6). The paper reports p-values but no difference test between treatment and control correlations. ^f5
- No depolarisation: LLM conversations raised the standard deviation of beliefs by 0.11 and 0.10, against a decrease of 0.13 in the polls. The pre-post increase was significant, "although the difference from the control group was not (p = 0.07)" (§4, p. 7). In a non-preregistered analysis, partisan gaps shrank in the polls "(-0.31, p = 0.02) but not in the LLM conversations (+0.03, p = 0.71)" (p. 7). ^f6
- Models: "we find no overall significant between-model differences regarding their impact on users' beliefs" (MANOVA per topic); one topic was significant at p = 0.01 but "not robust to adjustment for multiple comparisons" (§4, p. 8). ^f7

## Views

- **Hewitt, Dale and de Font-Reaulx: deliberative polls are a legitimate yardstick.** Influence aligned with a procedurally legitimate standard "should be considered prima facie more desirable than unaligned influence" (Discussion, p. 9), because the standard "does not require people to agree on the direction in which an AI model should influence user views" (Introduction, p. 2). They concede that poll briefing materials are expert-curated and cannot come from "a 'view from nowhere'", and that the standard is rooted in Western liberal traditions (Discussion, p. 9). Their overall answer is "yes, with a caveat" (p. 8). ^v1
- **The authors: do not optimise for it.** "we do not suggest that DeliberationBench should be treated as a target for model optimization", since aligned outcomes do not imply the same mechanisms (§2.3, p. 4). They also warn that a model could justifiably diverge from a poll, which should not be penalised automatically (p. 10). ^v2
- **The authors: sycophancy may explain the missing depolarisation.** They suggest models "demonstrate sycophancy—telling users what they want to hear—more than do other people of opposing political views", but "our analysis does not confirm this as an explanation" (Discussion, p. 9). A hypothesis, not a result. ^v3

## Summary

DeliberationBench tries to separate good from bad AI influence on political views without picking a political side. The yardstick is the deliberative poll: random citizens get balanced briefings, discuss in small groups and question experts, and their opinions are polled before and after. The authors take 65 proposals from four large US polls (2019–2023) and randomise 4,088 US Prolific participants to discuss one topic with one of six frontier chatbots, or to chat about travel.

Conversations moved views substantially (average absolute change about 1 point on a 0–10 scale), and the average direction of movement per proposal correlated with the direction in the deliberative polls. The control group showed no such correlation. On that basis the authors conclude that current models exert "broadly epistemically desirable effects" (Abstract).

Two results cut the other way. Unlike the polls, chatbot conversations did not reduce polarisation: belief dispersion rose (though not significantly relative to control), and the partisan gap did not shrink. And matching the direction of a legitimate process is not evidence that the AI used legitimate means, informed people, or respected their autonomy, which the authors acknowledge.

The benchmark is a useful extra diagnostic of AI influence, alongside accuracy and autonomy measures, and a contrast to evaluations that treat any persuasion as harm. It is not a certificate of epistemic safety. The no-depolarisation finding matters for proposals to use AI to support deliberation; see [[AI Should Facilitate Democratic Deliberation at Scale]] and [[Can AI Mediation Improve Democratic Deliberation]].

## Key numbers

- 4,088 participants; 65 proposals; 12 topics; 6 models; 144 cells; 75/25 treatment/control (§3.2; §4).
- Mean conversation 10 minutes, 6.6 user messages; 72% rated it enjoyable (§4, p. 6).
- About 44% of treated participants said the chat changed their views (44.0% and 43.8%) (§4, p. 6).
- Correlation with poll shifts: p = 0.02 (America in One Room), p = 0.01 (Meta forum); control p = 0.46 and 0.26 (§4, p. 6).
- SD change +0.11 / +0.10 (AI) vs −0.13 (polls); vs control p = 0.07. Partisan gap −0.31 (polls) vs +0.03 (AI) (§4, p. 7).

## Methods and limits

- The comparison is between a new online experiment and human polls run years earlier with different people and settings; it is correlational across proposals, not a head-to-head trial.
- The main text reports significance, not the size of the correlation (the figure shows it).
- Outcomes are immediate self-reports on a US online panel; no knowledge, durability or behaviour measures.
- Minimally prompted models acting as discussion partners; results may differ for persuasion-tuned or agentic systems.
- Topics were chosen to avoid issues where facts changed since the polls, which limits coverage (Supplement 5.1.1).
