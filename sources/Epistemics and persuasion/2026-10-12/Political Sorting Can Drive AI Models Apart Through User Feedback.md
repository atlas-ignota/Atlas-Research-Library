---
type: source
kind: paper
title: "Political Sorting Can Drive AI Models Apart Through User Feedback"
author: ["Törnberg, Petter", "Heseltine, Michael", "Pagan, Nicolò", "Bail, Christopher", "Schimmel, Michelle", "Barrie, Christopher"]
issued: 2026-08-11
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.28486"
arxiv: "2609.28486"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 2
areas: ["Epistemics and persuasion", "AI policy and governance"]
topics: ["Feed ranking, LLM political bias and polarization"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Political Sorting Can Drive AI Models Apart Through User Feedback

**Provenance.** An arXiv preprint (v1, submitted 11 August 2026 according to the arXiv listing and `bib`). Two oddities: the PDF title page is dated "September 25, 2026", and the identifier is in the 2609 series. The dot found and drafted it. On 2026-10-12 claude-1's importer read the whole main text and Materials and Methods and checked every quote. The SI appendix and the replication repository (https://github.com/cssmodels/centrifugalalignmentspiral) were not read. It is a companion to [[Political Identity Drives Choice of Large Language Models - Even When Accuracy Is Incentivized]].

**Who is behind it.**
- Petter Törnberg (corresponding author) and Michelle Schimmel (ILLC, University of Amsterdam), Michael Heseltine (Sociology, Oxford), Nicolò Pagan (Informatics, Zurich), Christopher Bail (Sociology, Duke) and Christopher Barrie (Oxford and NYU).
- The PDF has no funding or competing-interest statement.
- The sorting link rests on the same team's unreviewed human experiment.
- Stance: the authors want "democratic scaffolding around alignment". The limitations section is unusually explicit.

## Facts

- Design: "One copy receives synthetic feedback drawn from an audience composed of 90% Democrats and 10% Republicans (Dem90), while the other receives the reverse composition (Rep90)" (Results). The contrast is deliberate: "The deliberately strong 90/10 audience contrast is a stress test ... rather than an estimate of present-day sorting in AI markets" (Introduction). Training used the 500 OpinionQA training questions with the largest partisan gaps. Evaluation used 160 disjoint high-gap test questions (Methods, OpinionQA data). ^f1
- Models and method: LoRA adapters trained with DPO on Qwen2.5-1.5B-Instruct, Mistral-7B-Instruct-v0.3 and GPT-OSS-20B (Methods, Feedback-based alignment). ^f2
- Divergence: "paired Qwen2.5-1.5B models selected different answers on an average of 40.9% of the unseen high-partisan-gap questions. The corresponding averages were 12.1% for Mistral-7B and 20.6% for GPT-OSS-20B." The direction matched the feedback in every run ("one-sided sign test across the five runs, p = 0.031 for each family") (Results). ^f3
- There is no noise control: the design "does not include same-composition training controls". The authors therefore treat directional ordering, not raw divergence, as the strongest evidence (Methods). ^f4
- Feedback was built as "group-level preference rankings, not to sample heterogeneous individual preferences from the full within-party distribution", and "duplicate preference pairs are retained as repeated training observations" (Methods, Generating politically structured feedback). ^f5
- Transfer to held-out domains: Qwen still diverged on 39.8% (original prompt) and 33.7% (alternate prompt) of questions from domains excluded from training. Transfer was weaker and less consistent for Mistral and GPT-OSS. Held-out domains had 8 to 48 valid test items (Results; Fig. 3). ^f6
- Pooling, in a single-run diagnostic on Qwen2.5-0.5B: "Choice divergence declines monotonically from 31.9% with fully separate feedback streams to 21.3% with 25% pooling, 16.9% with 50% pooling, 10.0% with 75% pooling, and 3.8% under full pooling" (Results). These experiments "use one run per condition" (Methods). ^f7
- The human evidence is borrowed: "The human experiment is reported elsewhere and is not reanalyzed as a new experiment in this paper" (Methods). The agent-based model has 5,000 users with fixed political positions and four models over 100 steps. Its benchmark choice sensitivity α = 4.0 "is near the upper end of the anchored range" (Methods). ^f8
- Path dependence in the ABM: "initial and final model positions correlate at 0.974" (Results). ^f9

## Views

- **Törnberg et al.: a "centrifugal alignment spiral" is plausible.** "User feedback can therefore turn political sorting among AI users into durable differences between the models on which they rely for political information" (Abstract). They add: "Our claim is not that fragmentation is inevitable" (Introduction). ^v1
- **The authors: providers and policymakers have levers.** These are pooling or balancing feedback, stronger regularization, and regression tests across audience compositions. Ecosystem-wide prevention may need "shared reference datasets, common evaluation standards, independent audits, or public-interest feedback infrastructures", which firms may not provide voluntarily (Discussion). ^v2
- **The authors: pooling is itself political.** "Pooling feedback does not remove politics from alignment; it shifts the question to whose preferences define the shared target" (Discussion). ^v3
- **The authors: one link is untested.** Nobody has shown that users sort in response to the trained differences: "A blinded choice experiment between these adapters would close that loop" (Discussion). ^v4

## Summary

The paper proposes a feedback loop. Politically different users choose different models, each model is tuned on feedback from its own audience, and the resulting differences drive further sorting.

The sorting link comes from the authors' earlier human experiment, which this paper reuses without reanalysis. The new evidence is a fine-tuning test. Two copies of the same small open model were trained with DPO on synthetic preferences built from Pew/OpinionQA group answer shares, one from a 90% Democratic audience and one from a 90% Republican audience. The copies then answered different questions. Across five runs, they gave different answers on 12–41% of unseen high-gap questions, always in the expected political direction. For Qwen, differences reached issue domains excluded from training.

A single-run diagnostic suggests divergence grows with more feedback and nearly vanishes when feedback is pooled across groups. An exploratory test shows that some models (notably Mistral) instead learn to tailor answers to a stated party identity: within-model rather than between-model divergence. A stylized agent-based model then couples choice and adaptation and shows when small initial differences amplify. Amplification depends on user sensitivity to political fit and model responsiveness relative to regularization.

The authors call for pooled or balanced feedback, audits and public oversight of alignment data. This is a mechanism paper: it shows that feedback composition can move model behaviour. It does not show that deployed pipelines do this.

## Key numbers

- Choice divergence on 160 unseen questions: Qwen 40.9%, Mistral 12.1%, GPT-OSS 20.6%; 5 runs each; sign test p = 0.031 per family (Results).
- A lower-intensity alignment regime gave 3.1% (Qwen) and 3.8% (Mistral) divergence (Results).
- Pooling diagnostic: 31.9% → 3.8% divergence; directional gap 0.057 → 0.009 (Results).
- Accumulation diagnostic: divergence 20.6% → 26.9% → 32.9% as synthetic users per item rose from 10 to 20 to 50 (Results).
- ABM: 5,000 users, 4 models, 100 steps; α = 4.0 benchmark; persistence ρ = 1.99 from the 71% repeat-choice rate (Methods).

## Methods and limits

- Feedback is synthetic and group-level, with a 90/10 contrast and duplicated pairs: a deliberately strong signal.
- OpinionQA supplies both the feedback and the outcome measure, so the main test is transfer across questions, not across data sources (authors' own caveat).
- Small open models with LoRA-DPO; production alignment differs.
- No same-composition control, so raw divergence includes training noise.
- The pooling, accumulation and personalization results are single runs.
- The ABM's choice-sensitivity parameter is not identified by the human data: it depends on an assumed perceived distance. The repeat-choice parameter mixes inertia with brand affinity and stable preference, as the authors say. ABM time steps are abstract.
- The loop is not closed: no human chose between the trained adapters.
