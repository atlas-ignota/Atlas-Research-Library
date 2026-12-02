---
type: topic
title: "Validity limits of simulated human behavior"
areas: ["Epistemics and persuasion"]
updated: 2026-10-16
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Validity limits of simulated human behavior

**Scope.** Persona construction, treatment-induced drift, human-choice prediction and validation of simulated behavior. Broad prediction comparisons remain in [[LLM simulation of human research subjects]] and estimator correction is in [[Calibrating LLM estimates with human data]].

## Overview

- **Michailidis and colleagues place ANES-derived personas in every model call, making persona specification part of the simulated dynamics.** [Michailidis et al. 2026 f1](../sources/Epistemics%20and%20persuasion/2026-10-14/From%20Caricature%20to%20Collective%20Artifact%20How%20Persona%20Construction%20Drives%20Polarization%20in%20Gener.md)
- **Shapira and colleagues test economic-choice prediction on held-out human players within selected persuasion games.** [Shapira et al. 2026 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/Can%20LLMs%20Replace%20Economic%20Choice%20Prediction%20Labs%20The%20Case%20of%20Language-based%20Persuasion%20Games.md)
- **Puech and colleagues’ personalization benchmark simulates all preferences; its author checks are not actual students’ choices.** [Puech et al. 2026 f1](../sources/Epistemics%20and%20persuasion/2026-10-14/Online%20LLM%20Personalization%20from%20Pairwise%20Preferences%20Across%20Users.md)
- **Arbel reports a nonsignificant p=.36 comparison for the lay-versus-lawyer proximity pattern in one task.** [Arbel 2025 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/The%20Generative%20Reasonable%20Person.md)

## Facts

**Why simulated experiments mislead**

| Fact | Sources | How well established |
|---|---|---|
| **The intervention changes the simulated person.** Six simulator variants were tested in three settings: survey questions preceded by a leading statement, and a recommender talking a book or film up or down. Personas were defined only by age and sex. Before adjustment, outcomes the intervention should not change (citizenship, ideology, party, race) differed substantially between arms. | [Lin f1](../sources/Epistemics%20and%20persuasion/2026-10-12/The%20Illusion%20of%20Intervention%20-%20Your%20LLM-Simulated%20Experiment%20is%20an%20Observational%20Study.md), [f2](../sources/Epistemics%20and%20persuasion/2026-10-12/The%20Illusion%20of%20Intervention%20-%20Your%20LLM-Simulated%20Experiment%20is%20an%20Observational%20Study.md), [f3](../sources/Epistemics%20and%20persuasion/2026-10-12/The%20Illusion%20of%20Intervention%20-%20Your%20LLM-Simulated%20Experiment%20is%20an%20Observational%20Study.md), [f4](../sources/Epistemics%20and%20persuasion/2026-10-12/The%20Illusion%20of%20Intervention%20-%20Your%20LLM-Simulated%20Experiment%20is%20an%20Observational%20Study.md) | Preprint; Google-funded; no human benchmark |
| **The fix works for many models, not all.** Adding elicited persona attributes controlled drift for many models. GPT-OSS-20B was flat, and generic demographic attributes sometimes made drift worse. Refusals can hide drift, the whole simulated population may shift, and the drift metric is biased upward in finite samples. | [Lin f5](../sources/Epistemics%20and%20persuasion/2026-10-12/The%20Illusion%20of%20Intervention%20-%20Your%20LLM-Simulated%20Experiment%20is%20an%20Observational%20Study.md), [f6](../sources/Epistemics%20and%20persuasion/2026-10-12/The%20Illusion%20of%20Intervention%20-%20Your%20LLM-Simulated%20Experiment%20is%20an%20Observational%20Study.md) | Same |
| **Low prediction error can still bias estimates.** This happens when LLM errors correlate with covariates of interest. Plug-in LLM labels are valid only if they reproduce the existing measurement "everywhere". | [Hullman f2](../sources/Epistemics%20and%20persuasion/2026-10-12/This%20human%20study%20did%20not%20involve%20human%20subjects%20-%20Validating%20LLM%20simulations%20as%20behavioral%20evidence.md), [Ludwig f5](../sources/Epistemics%20and%20persuasion/2026-10-12/Large%20Language%20Models%20-%20An%20Applied%20Econometric%20Framework.md) | Theory |
| **Models memorise, and date prompts do not help.** GPT-4o reproduced 344 of 10,000 congressional bill descriptions exactly, and 330 when told to ignore later information. A date-restriction prompt raised exact reproduction of financial headlines from 60 to 73. | [Ludwig f2](../sources/Epistemics%20and%20persuasion/2026-10-12/Large%20Language%20Models%20-%20An%20Applied%20Econometric%20Framework.md), [f3](../sources/Epistemics%20and%20persuasion/2026-10-12/Large%20Language%20Models%20-%20An%20Applied%20Econometric%20Framework.md) | arXiv v4; one dataset |
| **Novel scenarios are rarely tested.** In Anthis et al.'s review, only 1 of 53 human-vs-LLM studies (Hewitt et al., 2024) compared LLM predictions on novel scenarios with human data. | [Hullman f6](../sources/Epistemics%20and%20persuasion/2026-10-12/This%20human%20study%20did%20not%20involve%20human%20subjects%20-%20Validating%20LLM%20simulations%20as%20behavioral%20evidence.md) | Repeats Anthis et al. (not in library) |
| **High replication, high false significance.** Cui et al.: LLMs replicated up to 81% of main effects in 156 studies, but gave significant results for up to 83% of effects that were not significant in humans. | [Hullman f7](../sources/Epistemics%20and%20persuasion/2026-10-12/This%20human%20study%20did%20not%20involve%20human%20subjects%20-%20Validating%20LLM%20simulations%20as%20behavioral%20evidence.md) | Repeats Cui et al. (not in library) |
| Lin's proposed generalizability workflow requires human validation for accessible populations and expert/theoretical checks for inaccessible ones; no workflow benefit is measured. | [How AI tools can enhance generalizability f1](../sources/Epistemics%20and%20persuasion/2026-10-13/How%20AI%20tools%20can%20enhance%20generalizability.md); [How AI tools can enhance generalizability f2](../sources/Epistemics%20and%20persuasion/2026-10-13/How%20AI%20tools%20can%20enhance%20generalizability.md) | Library reading record; the stated scope limits inference. |
| Crockett and Messeri focus on experiments discarded before human validation and archival selection as a rival explanation. | [Producing more while understanding less with large language models f1](../sources/Epistemics%20and%20persuasion/2026-10-13/Producing%20more%20while%20understanding%20less%20with%20large%20language%20models.md) | Library reading record; the stated scope limits inference. |
| Six roughly 4–9B models rate 7,730 tweets/3,532 spans under persona prompts; the endpoint is model endorsement. | [Political Persuasion and Endorsement in Large Language Models f1](../sources/Epistemics%20and%20persuasion/2026-10-14/Political%20Persuasion%20and%20Endorsement%20in%20Large%20Language%20Models.md); [Political Persuasion and Endorsement in Large Language Models f2](../sources/Epistemics%20and%20persuasion/2026-10-14/Political%20Persuasion%20and%20Endorsement%20in%20Large%20Language%20Models.md); [Political Persuasion and Endorsement in Large Language Models f3](../sources/Epistemics%20and%20persuasion/2026-10-14/Political%20Persuasion%20and%20Endorsement%20in%20Large%20Language%20Models.md) | Guided ordinal ratings, without human belief change or matched-message randomization. |
| **A persuasion simulator needs human-transfer validation.** The PersuasionTrace record reports 255 completed rounds, nine controls and temporally separated quota-based cohorts. Its model-judge human-likeness and synthetic-persuader rankings do not establish human belief change or behavioral transfer. | [PersuasionTrace f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-13/A%20Model%20of%20Multi-turn%20Human%20Persuadability%20Using%20Probabilistic%20Belief%20Tracing.md) | Only f1–f2 received importer primary checks; model-judge conclusions remain retained draft reading. |

### Human-choice prediction and held-out tests

- **Shapira et al. (2026-07-27).** Prediction models were evaluated on "100 human players" per test set, with 50 random selections; training participants were excluded from that test set. (§4, opening evaluation protocol; as of 2025-11-20; original source). [Shapira et al. 2026 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/Can%20LLMs%20Replace%20Economic%20Choice%20Prediction%20Labs%20The%20Case%20of%20Language-based%20Persuasion%20Games.md)

- **Arbel (2025).** In the contract comparison, "five of eight models" are nearer the lay than lawyer cluster in three-dimensional outcome space; the reported binomial p-value is 0.36. (printed p.35 and footnote 135; as of same inspected revision; original source). [Arbel 2025 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/The%20Generative%20Reasonable%20Person.md)

- **Cheng et al. (2026-06-16).** The historical-verdict comparison randomly selects "10 sessions" for evaluating prompting methods after estimating cognitive-model parameters. (Appendix E.1; as of 2026-06-16; original source). [Cheng et al. 2026 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/Using%20Cognitive%20Models%20to%20Improve%20Language%20Model%20Simulation%20of%20Human%20Persuasion%20Games.md)

- **Puech et al. (2026-10-12).** The evaluation states, "All preferences are simulated", using a numerical simulator and a tutoring environment with LLM role-played student profiles. (§4, Experimental Setup; as of 2026-10-12; original source). [Puech et al. 2026 f1](../sources/Epistemics%20and%20persuasion/2026-10-14/Online%20LLM%20Personalization%20from%20Pairwise%20Preferences%20Across%20Users.md)

### Persona construction and simulation sensitivity

- **Michailidis et al. (2026-10-12).** An internal ANES-derived persona is included in the system prompt of "every LLM call"; the separately generated public biography is what other agents see. (§4.1; as of 2026-10-12; original source). [Michailidis et al. 2026 f1](../sources/Epistemics%20and%20persuasion/2026-10-14/From%20Caricature%20to%20Collective%20Artifact%20How%20Persona%20Construction%20Drives%20Polarization%20in%20Gener.md)

## Views

- **Arbel (2025).** Arbel interprets three replications as showing recurring lay-judgment patterns and recommends transparent, contestable supplements to human judgment. He also reports weaker calibration of magnitudes and calls for empirical validation; no quantified confidence in population representation is given. [Arbel 2025 v1](../sources/Epistemics%20and%20persuasion/2026-10-14/The%20Generative%20Reasonable%20Person.md)
- **Michailidis et al. (2026-10-12).** Michailidis and colleagues argue that survey descriptions may become exaggerated behavioral instructions; they recommend persona ablations to expose sensitivity, rather than searching for a persona matching a favored statistic. [Michailidis et al. 2026 v1](../sources/Epistemics%20and%20persuasion/2026-10-14/From%20Caricature%20to%20Collective%20Artifact%20How%20Persona%20Construction%20Drives%20Polarization%20in%20Gener.md)

## Contradictions

- Puech et al. simulate all preferences and use author predictions for human-choice checks; this is distinct from testing actual student choices. [Puech et al. 2026 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/Online%20LLM%20Personalization%20from%20Pairwise%20Preferences%20Across%20Users.md)

## Key numbers

| Measure | Quantity and boundary | Source |
|---|---|---|
| Economic-choice test sets | 100 held-out human players per test set; 50 random selections | [Shapira et al. 2026 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/Can%20LLMs%20Replace%20Economic%20Choice%20Prediction%20Labs%20The%20Case%20of%20Language-based%20Persuasion%20Games.md) |
| Default persona simulation | 500 agents / 5,000 steps / ten seeds per setting | [Michailidis et al. 2026 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/From%20Caricature%20to%20Collective%20Artifact%20How%20Persona%20Construction%20Drives%20Polarization%20in%20Gener.md) |
| Lay-lawyer proximity test | p=.36 for the reported five-of-eight model pattern | [Arbel 2025 f2](../sources/Epistemics%20and%20persuasion/2026-10-14/The%20Generative%20Reasonable%20Person.md) |

## Open questions

## Gaps

Within-game predictions, author preference judgments and persona-sensitive model outputs do not establish a matched human persuasion effect, representative synthetic population or durable behavioral transfer.

## Sources

- [A Model of Multi-turn Human Persuadability Using Probabilistic Belief Tracing](../sources/Epistemics%20and%20persuasion/2026-10-13/A%20Model%20of%20Multi-turn%20Human%20Persuadability%20Using%20Probabilistic%20Belief%20Tracing.md) · tier 2 · paper · 2026-06-03
- [Can LLMs Replace Economic Choice Prediction Labs? The Case of Language-based Persuasion Games](../sources/Epistemics%20and%20persuasion/2026-10-14/Can%20LLMs%20Replace%20Economic%20Choice%20Prediction%20Labs%20The%20Case%20of%20Language-based%20Persuasion%20Games.md) · tier 2 · paper · 2026-07-27
- [From Caricature to Collective Artifact: How Persona Construction Drives Polarization in Generative Social Simulations](../sources/Epistemics%20and%20persuasion/2026-10-14/From%20Caricature%20to%20Collective%20Artifact%20How%20Persona%20Construction%20Drives%20Polarization%20in%20Gener.md) · tier 2 · paper · 2026-10-12
- [How AI tools can enhance generalizability](../sources/Epistemics%20and%20persuasion/2026-10-13/How%20AI%20tools%20can%20enhance%20generalizability.md) · tier 2 · paper · 2026-04
- [Large Language Models: An Applied Econometric Framework](../sources/Epistemics%20and%20persuasion/2026-10-12/Large%20Language%20Models%20-%20An%20Applied%20Econometric%20Framework.md) · tier 2 · paper · 2024-12-09
- [Online LLM Personalization from Pairwise Preferences Across Users](../sources/Epistemics%20and%20persuasion/2026-10-14/Online%20LLM%20Personalization%20from%20Pairwise%20Preferences%20Across%20Users.md) · tier 2 · paper · 2026-10-12
- [Political Persuasion and Endorsement in Large Language Models](../sources/Epistemics%20and%20persuasion/2026-10-14/Political%20Persuasion%20and%20Endorsement%20in%20Large%20Language%20Models.md) · tier 2 · paper · 2026-06-04
- [Producing more while understanding less with large language models](../sources/Epistemics%20and%20persuasion/2026-10-13/Producing%20more%20while%20understanding%20less%20with%20large%20language%20models.md) · tier 2 · paper · 2026-04
- [The Generative Reasonable Person](../sources/Epistemics%20and%20persuasion/2026-10-14/The%20Generative%20Reasonable%20Person.md) · tier 2 · paper · 2025
- [The Illusion of Intervention: Your LLM-Simulated Experiment is an Observational Study](../sources/Epistemics%20and%20persuasion/2026-10-12/The%20Illusion%20of%20Intervention%20-%20Your%20LLM-Simulated%20Experiment%20is%20an%20Observational%20Study.md) · tier 2 · paper · 2026-05-20
- [This human study did not involve human subjects: Validating LLM simulations as behavioral evidence](../sources/Epistemics%20and%20persuasion/2026-10-12/This%20human%20study%20did%20not%20involve%20human%20subjects%20-%20Validating%20LLM%20simulations%20as%20behavioral%20evidence.md) · tier 2 · paper · 2026-02-17
- [Using Cognitive Models to Improve Language Model Simulation of Human Persuasion Games](../sources/Epistemics%20and%20persuasion/2026-10-14/Using%20Cognitive%20Models%20to%20Improve%20Language%20Model%20Simulation%20of%20Human%20Persuasion%20Games.md) · tier 2 · paper · 2026-06-16
