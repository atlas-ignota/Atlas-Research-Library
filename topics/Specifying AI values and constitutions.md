---
type: topic
title: "Specifying AI values and constitutions"
areas: ["AI security and control"]
updated: 2026-10-17
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Specifying AI values and constitutions

**Scope.** Public input into model principles, interpretation and measured adherence, expressed values and interpretable constitutional rewards. [[AI character proposals and constitutional legitimacy]] covers normative designs and political legitimacy; [[Preserving dissent and using collective input]] covers minority input and synthesis.

**Read this first.** Participation, preference, judge-rated adherence, expressed-value labels and deployment behavior are different endpoints. Evidence is researcher/lab-run and population-specific. The newly archived reward study retains its two-fact importer check; archiving does not validate its unsampled draft findings.

## Overview

- **Public input remains mediated by recruitment, researchers and aggregation.** CCAI, GCAI and PRISM document distinct participation and evaluation designs, rather than a unique public mandate. [CCAI f1–f4](../sources/AI%20policy%20and%20governance/2026-10-12/Collective%20Constitutional%20AI%20-%20Aligning%20a%20Language%20Model%20with%20Public%20Input.md); [GCAI f1–f3](../sources/AI%20policy%20and%20governance/2026-10-12/Beyond%20Preferences%20-%20Learning%20Alignment%20Principles%20Grounded%20in%20Human%20Reasons%20and%20Values.md); [PRISM f1–f3](../sources/AI%20policy%20and%20governance/2026-10-12/The%20PRISM%20Alignment%20Dataset.md).
- **Principles leave consequential interpretive discretion.** C3AI, discretion and statutory/case-law approaches test or propose ways to make principles operational; judge scores and internal consistency do not establish fidelity to intended values. [C3AI f1–f3](../sources/AI%20security%20and%20control/2026-10-12/C3AI%20-%20Crafting%20and%20Evaluating%20Constitutions%20for%20Constitutional%20AI.md); [Discretion f1–f3](../sources/AI%20security%20and%20control/2026-10-12/AI%20Alignment%20at%20Your%20Discretion.md).
- **Expressed-value profiles depend on model, task, sample and labeller.** Anthropic's original private sample limits external replication; the labeller's own biases and language checks qualify the measurements. [Values f1–f5](../sources/Epistemics%20and%20persuasion/2026-10-12/Claude's%20values%20across%20models%20and%20languages.md).
- **Interpretable rewards provide a bounded steering mechanism.** The checked constitution/reward construction is useful; retained draft evaluation claims do not establish independently verified frontier deployment adherence. [Rewards f1–f2 and Methods](../sources/Epistemics%20and%20persuasion/2026-10-13/From%20Constitutions%20to%20Control%20Interpretable%20Rewards%20for%20Aligning%20Language%20Models.md).

## Facts

**Public input and stakeholder elicitation**

| Fact | Sources | How well established |
|---|---|---|
| **CCAI drew on about a thousand US adults.** "1002 participants contributed 1127 statements and cast 38,252 votes"; 275 statements remained after moderation. The sample targeted US adults by age, gender, income and geography, screened out people unfamiliar with generative AI, and could not include race. | [CCAI f1; f2](../sources/AI%20policy%20and%20governance/2026-10-12/Collective%20Constitutional%20AI%20-%20Aligning%20a%20Language%20Model%20with%20Public%20Input.md) | Peer-reviewed (FAccT 2024); Anthropic and CIP ran it; US only |
| **Researchers shaped the final text.** They kept top statements by group-aware consensus up to 95 ideas (effective threshold 0.723), then deduplicated and reworded them by hand. Seven of the 21 seed statements were inspired by Anthropic's Standard constitution. | [CCAI f3](../sources/AI%20policy%20and%20governance/2026-10-12/Collective%20Constitutional%20AI%20-%20Aligning%20a%20Language%20Model%20with%20Public%20Input.md) | Same |
| **The Public constitution shifted bias and opinion scores, not capability.** The models differed only in constitution, with "roughly 50% overlap in concepts". The Public model was less biased on all nine BBQ dimensions and 2–3 points lower on OpinionQA, which the authors attribute to more refusals. MMLU (72.3 vs 72.4) and GSM8K (85.6 vs 85.2) were level. | [CCAI f4; f5; f6; f7; f8](../sources/AI%20policy%20and%20governance/2026-10-12/Collective%20Constitutional%20AI%20-%20Aligning%20a%20Language%20Model%20with%20Public%20Input.md) | Same; equivalence not formally tested |
| **Adherence was not measured.** The evaluations "do not directly assess whether the models adhere to given principles", and trade-offs between principles were not tackled. | [CCAI f9](../sources/AI%20policy%20and%20governance/2026-10-12/Collective%20Constitutional%20AI%20-%20Aligning%20a%20Language%20Model%20with%20Public%20Input.md) | Authors' statement |
| **GCAI won as a whole document, not principle by principle.** 51 raters preferred the GCAI constitution 41 to 10 personally, 40 to 10 (1 tie) for governing AI for the US, and 43 to 2 (6 ties) on moral grounding. The other 50, rating principles singly, found no significant difference on personal or governance preference or six of seven dimensions. The comparison also changed the data source. | [GCAI f1; f2; f3](../sources/AI%20policy%20and%20governance/2026-10-12/Beyond%20Preferences%20-%20Learning%20Alignment%20Principles%20Grounded%20in%20Human%20Reasons%20and%20Values.md) | Preprint (Jan 2026); small Prolific samples |
| **GCAI-trained models were close on benchmarks.** On Mistral-7B, MMLU differed by 0.33 points and BBQ was nearly identical. Coders found more harm-reduction themes for GCAI on 100 ALERT prompts; overlap with ALERT training prompts is not ruled out. GCAI "does not have a method for ratifying the constitutions it generates". | [GCAI f4; f5](../sources/AI%20policy%20and%20governance/2026-10-12/Beyond%20Preferences%20-%20Learning%20Alignment%20Principles%20Grounded%20in%20Human%20Reasons%20and%20Values.md) | Same |
| **PRISM: 1,500 people and 21 models.** English-speaking crowdworkers from 75 countries held 8,011 conversations with 21 LLMs in November–December 2023. The sample "still skews White, Western and educated". Census-matched UK and US samples shrank to 243 and 230 after rebalancing. | [PRISM f1; f2; f3](../sources/AI%20policy%20and%20governance/2026-10-12/The%20PRISM%20Alignment%20Dataset.md) | Peer-reviewed (NeurIPS 2024 Datasets track) |
| **People disagree about whether AI should share their values.** Ratings of the importance of value alignment were nearly normal (µ = 54, σ = 26); agreement was high on factuality and helpfulness. | [PRISM f4](../sources/AI%20policy%20and%20governance/2026-10-12/The%20PRISM%20Alignment%20Dataset.md) | Same |
| **The rater sample decides which model wins.** "Samples of 100 people introduce significant noise". Rankings move by topic and region and differ from Chatbot Arena. The model that maximises US choice probability reaches 45%, and sampling one group tends to lower out-group welfare. Replies were capped at 50 words, and the welfare test only chooses among existing models. | [PRISM f5; f6](../sources/AI%20policy%20and%20governance/2026-10-12/The%20PRISM%20Alignment%20Dataset.md) | Same |

**Wording, discretion and interpretation of principles**

| Fact | Sources | How well established |
|---|---|---|
| **Wording changes human agreement modestly.** C3AI cut 495 items to 185 principles. A Llama-3-8B judge guided by each principle matched human choices 57.8% of the time on average. Positive framing had an odds ratio of 1.27 (1.22–1.32), which the paper misreads as "27% more likely". Framing was labelled after the fact, not randomised. | [C3AI f1; f2; f3](../sources/AI%20security%20and%20control/2026-10-12/C3AI%20-%20Crafting%20and%20Evaluating%20Constitutions%20for%20Constitutional%20AI.md) | Peer-reviewed (WWW 2025); one model family; the judge picks the human choice 77.1% of the time even with a mismatched principle |
| **A short constitution did about as well as a long one.** Llama-3-8B trained on 15 EGA-selected principles vs Anthropic's full 58: jailbreak 0.580 → 0.679; exaggerated safety (lower is better) 0.420 → 0.390; misuse 0.700 → 0.688; MMLU 0.660 → 0.663; GSM8K 0.492 → 0.484. | [C3AI f4; f5](../sources/AI%20security%20and%20control/2026-10-12/C3AI%20-%20Crafting%20and%20Evaluating%20Constitutions%20for%20Constitutional%20AI.md) | Same; single scores, no uncertainty |
| **Models follow different principles from those humans favour.** Both fine-tuned models did better (win rate > .55) on negatively framed safety principles and "struggled (win rate < .35)" with positive and abstract ones. | [C3AI f6](../sources/AI%20security%20and%20control/2026-10-12/C3AI%20-%20Crafting%20and%20Evaluating%20Constitutions%20for%20Constitutional%20AI.md) | Same; judged by another Llama-3-8B |
| **Principles leave gaps that annotators fill.** Using the 21 CCAI seed principles with GPT-4o as oracle on two harmlessness datasets, about 80–85% of response pairs show consensus or indifference; principles conflict in the rest. Human labels went against a clear consensus 28.9% of the time on HH and 14.0–20.0% on PKU (Table 1). | [Discretion f1; f2; f3](../sources/AI%20security%20and%20control/2026-10-12/AI%20Alignment%20at%20Your%20Discretion.md) | Preprint (Feb 2025); circular oracle; borrowed principle list |
| **Trained models do not inherit human principle priorities.** Reward models diverged from human prioritisation by about 15–20%; RLHF-trained Llama-3 8B and Mistral-7B by about 40–70%. GPT-4o scored 35.1 (HH) and 25.1 (PKU), Claude 3.5 Sonnet 36.6 and 22.2, DeepSeek-V3 52.8 and 16.1. | [Discretion f4; f5](../sources/AI%20security%20and%20control/2026-10-12/AI%20Alignment%20at%20Your%20Discretion.md) | Same; preferences elicited by asking the model |
| **Judges disagree on how constitutional rules apply.** On 56 rules adapted from Claude's constitution and 5,000 WildChat scenarios, "20 rules exhibit non-zero entropy on more than 50% of the tested scenarios". All five open judge models lean toward broad readings. | [Statutory f1; f2; f3; f4](../sources/AI%20security%20and%20control/2026-10-12/Statutory%20Construction%20and%20Interpretation%20for%20Artificial%20Intelligence.md) | Preprint (Sept 2025); open models; English only |
| **Refinement removes disagreement but can change meaning.** Revisions brought entropy near zero for five rules, checked by seven annotators. One revision listed for Rule 53 ("minimize long-term risks for humanity") adds a "song or rhyme designed to teach or promote positive behaviors". | [Statutory f5; f6](../sources/AI%20security%20and%20control/2026-10-12/Statutory%20Construction%20and%20Interpretation%20for%20Artificial%20Intelligence.md) | Same; small human check |
| **Precedents beat written rules at matching a community's past decisions.** With retrieved precedents, decisions were more accurate in 4 of 5 groups: +16.0–23.3 points for humans and +20.8–32.9 for the LLM. "Ground truth" is the group's past labels. Reddit cells are thin (3, 2 and 1 batches of 10 cases). Non-binding examples did no better than rules in four groups. | [Case law f2; f3; f4; f6](../sources/AI%20policy%20and%20governance/2026-10-12/Case%20Law%20Grounding%20-%20Using%20Precedents%20to%20Align%20Decision-Making%20for%20Humans%20and%20AI.md) | Peer-reviewed (ACM CI 2025); one 2024 OpenAI model |

**What deployed models express**

| Fact | Sources | How well established |
|---|---|---|
| **Anthropic measured its own models' values in use.** 309,815 Claude.ai conversations with subjective tasks, from two weeks in May 2026, across Sonnet 4.6, Opus 4.6 and Opus 4.7 and the top 20 languages: roughly 5,000 per model-language pair, some cells short (Hindi with Opus 4.6, n = 1,174). | [Values f1](../sources/Epistemics%20and%20persuasion/2026-10-12/Claude's%20values%20across%20models%20and%20languages.md) | Lab self-report; private data |
| **Four axes explain a small share.** 339 high-level values are compressed into four axes that "capture 15% of the variation" after controlling for task, topic and user values; the controls account for 31.7%. The authors "do not imply that Claude intrinsically holds values". | [Values f2](../sources/Epistemics%20and%20persuasion/2026-10-12/Claude's%20values%20across%20models%20and%20languages.md) | Same |
| **Model and language differences are small but structured.** Sonnet 4.6 leans warm, deferential and brief; Opus 4.7 toward rigor, caution and depth. Warmth peaks in Arabic and Hindi, rigor in English and Russian. | [Values f3; f4](../sources/Epistemics%20and%20persuasion/2026-10-12/Claude's%20values%20across%20models%20and%20languages.md) | Same; correlational |
| **The labeller has biases of its own.** Translating 800 conversations into eight languages changed only 11 of 339 values, but the labeller tags warmth more when replies contain emojis or kinship terms. | [Values f5](../sources/Epistemics%20and%20persuasion/2026-10-12/Claude's%20values%20across%20models%20and%20languages.md) | Same; the labeller is a Claude model |

**Interpretable constitutional rewards**

| Fact | Sources | How well established |
|---|---|---|
| The constitutional-reward study derives 329 criteria and 89 active items, with base models judging their own candidates. Three open models train through reward-selected supervised fine-tuning on fixed pools. | [From Constitutions to Control Interpretable Rewards for Aligning Language Models f1; From Constitutions to Control Interpretable Rewards for Aligning Language Models f2](../sources/Epistemics%20and%20persuasion/2026-10-13/From%20Constitutions%20to%20Control%20Interpretable%20Rewards%20for%20Aligning%20Language%20Models.md) | Inspectable synthetic-reward demonstration, not on-policy RL or comprehensive alignment. |

- Perez and Wimer propose operative/meta-code with deliberative correction; their speculative legal architecture is not an implemented constitutional control. [Algorithmic Constitutionalism c2i-20261015-007-f1](../sources/AI%20policy%20and%20governance/2026-10-15/Algorithmic%20Constitutionalism.md).

### Exception judgments and authority

- Teaching AI to Handle Exceptions retains 303 US participants over ten scenarios and reorders levels post hoc for monotonic human refusal; order correlation is .77. [DiSorbo / Ju 2025 f1](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/Teaching%20AI%20to%20Handle%20Exceptions%20Supervised%20Fine-Tuning%20with%20Human-Aligned%20Judgment.md).

### Training and evaluation of expressed preferences

- Character Training for Risk-Averse Agents uses constitutional LoRA distillation with reverse-KL loss on 960 free-form prompts across four models; payoff-choice proxies do not demonstrate stable bargaining or safe control of deployed agents. [Dhoot 2026 f1](../sources/AI%20security%20and%20control/2026-10-15/Character%20Training%20-%20Uneven%20Generalization%20Not%20Validated%20Control.md)

## Views

| Who | View | Weight | Source |
|---|---|---|---|
| Huang et al. (Anthropic and CIP) | Public input into model principles is feasible and useful, and consensus may cross partisan lines. It is not participation in governance decisions. | Developer evaluating its own variants; one US exercise | [CCAI v1; v2; v3](../sources/AI%20policy%20and%20governance/2026-10-12/Collective%20Constitutional%20AI%20-%20Aligning%20a%20Language%20Model%20with%20Public%20Input.md) |
| Kyrychenko et al. (Nokia Bell Labs) | Frame principles positively and as behaviour. Design and adherence can diverge. 15 of 58 principles made an effective constitution. | Methods paper; one model family | [C3AI v1; v2; v3](../sources/AI%20security%20and%20control/2026-10-12/C3AI%20-%20Crafting%20and%20Evaluating%20Constitutions%20for%20Constitutional%20AI.md) |
| Bell et al. (Duke) | People judge a constitution as a whole. Generated constitutions need stakeholder ratification before use. | Preprint; 51 raters | [GCAI v1; v2](../sources/AI%20policy%20and%20governance/2026-10-12/Beyond%20Preferences%20-%20Learning%20Alignment%20Principles%20Grounded%20in%20Human%20Reasons%20and%20Values.md) |
| Buyl et al. | Alignment discretion is unchecked ("a kangaroo court"); report discretion metrics in model cards. RLHF may not transfer human priorities, and explicit principles alone are insufficient. | Advocacy tone; circular oracle; OpenAI credits | [Discretion v1; v2; v3](../sources/AI%20security%20and%20control/2026-10-12/AI%20Alignment%20at%20Your%20Discretion.md) |
| Kirk et al. (PRISM) | No single LLM will satisfy a population. Preferences are not welfare; show disagreement before aggregating. Participation in feedback is thin. | Peer-reviewed dataset; funders include OpenPhil and labs' credits | [PRISM v1; v2; v3](../sources/AI%20policy%20and%20governance/2026-10-12/The%20PRISM%20Alignment%20Dataset.md) |
| Chen and Zhang | Precedents should complement written rules, not replace them. | Small samples | [Case law v1](../sources/AI%20policy%20and%20governance/2026-10-12/Case%20Law%20Grounding%20-%20Using%20Precedents%20to%20Align%20Decision-Making%20for%20Humans%20and%20AI.md) |
| He, Nadeem et al. | Interpretive ambiguity is a neglected alignment problem; legal tools help but by rule; consistency is not fidelity. | Preprint; open models | [Statutory v1; v2; v3](../sources/AI%20security%20and%20control/2026-10-12/Statutory%20Construction%20and%20Interpretation%20for%20Artificial%20Intelligence.md) |
| Anthropic authors | Profile values before and after release to flag shifts. The method "is tracking something real". Unsure how much language variation is desirable. | Lab grading its own model; validation by reputation | [Values v1; v2; v3](../sources/Epistemics%20and%20persuasion/2026-10-12/Claude's%20values%20across%20models%20and%20languages.md) |
| Gaebler and colleagues | Inspectable components offer control over competing objectives. | Retained draft assessment: single-run variability, automated judges, limited capability checks and untested on-policy exploitation/human construct validation; these cautions were not independently sampled in the import. | [From Constitutions to Control Interpretable Rewards for Aligning Language Models v1](../sources/Epistemics%20and%20persuasion/2026-10-13/From%20Constitutions%20to%20Control%20Interpretable%20Rewards%20for%20Aligning%20Language%20Models.md) |

## Contradictions

- **Human agreement and model adherence point opposite ways.** Positively framed principles agree more with human choices ([C3AI f3](../sources/AI%20security%20and%20control/2026-10-12/C3AI%20-%20Crafting%20and%20Evaluating%20Constitutions%20for%20Constitutional%20AI.md)), but trained models follow negatively framed safety principles better ([f6](../sources/AI%20security%20and%20control/2026-10-12/C3AI%20-%20Crafting%20and%20Evaluating%20Constitutions%20for%20Constitutional%20AI.md)). CCAI's Public constitution leans to positive framing ([CCAI f5](../sources/AI%20policy%20and%20governance/2026-10-12/Collective%20Constitutional%20AI%20-%20Aligning%20a%20Language%20Model%20with%20Public%20Input.md)).
- **GCAI: preferred as a document, not as principles.** 41 to 10 for the whole constitution ([GCAI f2](../sources/AI%20policy%20and%20governance/2026-10-12/Beyond%20Preferences%20-%20Learning%20Alignment%20Principles%20Grounded%20in%20Human%20Reasons%20and%20Values.md)) against no significant difference principle by principle ([f3](../sources/AI%20policy%20and%20governance/2026-10-12/Beyond%20Preferences%20-%20Learning%20Alignment%20Principles%20Grounded%20in%20Human%20Reasons%20and%20Values.md)). The authors read synergy ([v1](../sources/AI%20policy%20and%20governance/2026-10-12/Beyond%20Preferences%20-%20Learning%20Alignment%20Principles%20Grounded%20in%20Human%20Reasons%20and%20Values.md)); the data-source change is a rival explanation ([f1](../sources/AI%20policy%20and%20governance/2026-10-12/Beyond%20Preferences%20-%20Learning%20Alignment%20Principles%20Grounded%20in%20Human%20Reasons%20and%20Values.md)).
- **Consensus or disagreement?** CCAI reports "relatively low polarization and high consensus" ([CCAI v2](../sources/AI%20policy%20and%20governance/2026-10-12/Collective%20Constitutional%20AI%20-%20Aligning%20a%20Language%20Model%20with%20Public%20Input.md)). PRISM finds near-normal disagreement on whether value alignment matters at all ([PRISM f4](../sources/AI%20policy%20and%20governance/2026-10-12/The%20PRISM%20Alignment%20Dataset.md)). A CIP–EIP funding call warns that "Bridging methods can flatten strongly held minority views into majority positions" ([EIP–CIP f6](../sources/The%20field/2026-10-12/Checks%20and%20Balances%20to%20Empower%20Citizens%20in%20an%20Automated%20Society.md)). The measures differ (statement voting vs importance ratings), so this is tension, not a direct conflict.
- CCAI labels the Elo row "Harmfulness" while the prose calls it harmlessness and draws a helpfulness conclusion from it ([CCAI f8](../sources/AI%20policy%20and%20governance/2026-10-12/Collective%20Constitutional%20AI%20-%20Aligning%20a%20Language%20Model%20with%20Public%20Input.md)); §4.1's "submitted 275 statements" is the post-moderation count ([f2](../sources/AI%20policy%20and%20governance/2026-10-12/Collective%20Constitutional%20AI%20-%20Aligning%20a%20Language%20Model%20with%20Public%20Input.md)).
- C3AI reads an odds ratio of 1.27 as "27% more likely" ([C3AI f3](../sources/AI%20security%20and%20control/2026-10-12/C3AI%20-%20Crafting%20and%20Evaluating%20Constitutions%20for%20Constitutional%20AI.md)).
- The discretion paper's text gives PKU arbitrariness as "15% to 20%" while Table 1 has 14.4 and 14.0 ([Discretion f3](../sources/AI%20security%20and%20control/2026-10-12/AI%20Alignment%20at%20Your%20Discretion.md)).
- The statutory paper's §5 claim that restricting interpreters cannot raise entropy ([Statutory f7](../sources/AI%20security%20and%20control/2026-10-12/Statutory%20Construction%20and%20Interpretation%20for%20Artificial%20Intelligence.md)) fails in general, by the importer's counterexample (note's "Methods and limits").

## Key numbers

| Measure | Value | Source |
|---|---|---|
| CCAI input | 1,002 participants; 1,127 statements; 38,252 votes; 275 after moderation | [CCAI f2](../sources/AI%20policy%20and%20governance/2026-10-12/Collective%20Constitutional%20AI%20-%20Aligning%20a%20Language%20Model%20with%20Public%20Input.md) |
| CCAI selection | Up to 95 ideas; effective GAC threshold 0.723 | [CCAI f3](../sources/AI%20policy%20and%20governance/2026-10-12/Collective%20Constitutional%20AI%20-%20Aligning%20a%20Language%20Model%20with%20Public%20Input.md) |
| Overlap of Public and Anthropic constitutions | About 50% of concepts | [CCAI f5](../sources/AI%20policy%20and%20governance/2026-10-12/Collective%20Constitutional%20AI%20-%20Aligning%20a%20Language%20Model%20with%20Public%20Input.md) |
| PRISM scale | 1,500 participants; 75 countries; 8,011 conversations; 21 LLMs | [PRISM f1](../sources/AI%20policy%20and%20governance/2026-10-12/The%20PRISM%20Alignment%20Dataset.md) |
| Importance of value alignment (PRISM) | µ = 54, σ = 26 | [PRISM f4](../sources/AI%20policy%20and%20governance/2026-10-12/The%20PRISM%20Alignment%20Dataset.md) |
| Best model's US choice probability | 45% | [PRISM f6](../sources/AI%20policy%20and%20governance/2026-10-12/The%20PRISM%20Alignment%20Dataset.md) |
| Principle–human agreement (C3AI judge) | 57.8% average | [C3AI f2](../sources/AI%20security%20and%20control/2026-10-12/C3AI%20-%20Crafting%20and%20Evaluating%20Constitutions%20for%20Constitutional%20AI.md) |
| Pairs where principles give consensus or indifference | About 80–85% | [Discretion f2](../sources/AI%20security%20and%20control/2026-10-12/AI%20Alignment%20at%20Your%20Discretion.md) |
| Human arbitrariness, HH | 28.9% | [Discretion f3](../sources/AI%20security%20and%20control/2026-10-12/AI%20Alignment%20at%20Your%20Discretion.md) |
| Rules with frequent judge disagreement | 20 of 56 | [Statutory f4](../sources/AI%20security%20and%20control/2026-10-12/Statutory%20Construction%20and%20Interpretation%20for%20Artificial%20Intelligence.md) |
| Accuracy gain from precedents | +16.0–23.3 points (humans); +20.8–32.9 (LLM); 4 of 5 groups | [Case law f3](../sources/AI%20policy%20and%20governance/2026-10-12/Case%20Law%20Grounding%20-%20Using%20Precedents%20to%20Align%20Decision-Making%20for%20Humans%20and%20AI.md) |
| Anthropic values sample | 309,815 conversations; about 5,000 per model-language pair | [Values f1](../sources/Epistemics%20and%20persuasion/2026-10-12/Claude's%20values%20across%20models%20and%20languages.md) |
| Variation captured by four value axes | 15% (controls: 31.7%) | [Values f2](../sources/Epistemics%20and%20persuasion/2026-10-12/Claude's%20values%20across%20models%20and%20languages.md) |
| GCAI whole-document preference | 41 vs 10 (51 raters) | [GCAI f2](../sources/AI%20policy%20and%20governance/2026-10-12/Beyond%20Preferences%20-%20Learning%20Alignment%20Principles%20Grounded%20in%20Human%20Reasons%20and%20Values.md) |

- Reward construction: 329 criteria, 89 active evaluation items and three models. These describe the study's construction/evaluation scope, not deployment coverage. [Rewards f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-13/From%20Constitutions%20to%20Control%20Interpretable%20Rewards%20for%20Aligning%20Language%20Models.md).

## Open questions

- Which independent evaluation tracks constitution-to-behavior fidelity on consequential held-back tasks, across labs and realistic updates, while retaining minority objections?

## Gaps

- No reviewed independent evaluation jointly establishes representative participation, interpretation fidelity and durable frontier deployment adherence. Public-input and preference studies do not by themselves supply a ratification process.
- Original private conversation samples limit replication of the reported expressed-value profiles, without establishing that outsiders cannot apply the method elsewhere.
- Judge validity, selected samples, model editions, proxy endpoints and unsampled reward-study draft claims remain source-specific limits. See the source records for table/prose, odds/probability and entropy interpretation cautions.

## Sources

- [Collective Constitutional AI: Aligning a Language Model with Public Input](../sources/AI%20policy%20and%20governance/2026-10-12/Collective%20Constitutional%20AI%20-%20Aligning%20a%20Language%20Model%20with%20Public%20Input.md) · tier 1 · paper · 2024
- [From Constitutions to Control: Interpretable Rewards for Aligning Language Models](../sources/Epistemics%20and%20persuasion/2026-10-13/From%20Constitutions%20to%20Control%20Interpretable%20Rewards%20for%20Aligning%20Language%20Models.md) · tier 1 · paper · 2026
- [AI Alignment at Your Discretion](../sources/AI%20security%20and%20control/2026-10-12/AI%20Alignment%20at%20Your%20Discretion.md) · tier 2 · paper · 2025
- [Algorithmic Constitutionalism](../sources/AI%20policy%20and%20governance/2026-10-15/Algorithmic%20Constitutionalism.md) · tier 2 · paper · 2026
- [C3AI: Crafting and Evaluating Constitutions for Constitutional AI](../sources/AI%20security%20and%20control/2026-10-12/C3AI%20-%20Crafting%20and%20Evaluating%20Constitutions%20for%20Constitutional%20AI.md) · tier 2 · paper · 2025
- [Character Training for Risk-Averse Agents](../sources/AI%20security%20and%20control/2026-10-15/Character%20Training%20-%20Uneven%20Generalization%20Not%20Validated%20Control.md) · tier 2 · paper · 2026
- [Statutory Construction and Interpretation for Artificial Intelligence](../sources/AI%20security%20and%20control/2026-10-12/Statutory%20Construction%20and%20Interpretation%20for%20Artificial%20Intelligence.md) · tier 2 · paper · 2025
- [Teaching AI to Handle Exceptions: Supervised Fine-Tuning with Human-Aligned Judgment](../sources/AI%20capabilities%20and%20trajectory/2026-10-14/Teaching%20AI%20to%20Handle%20Exceptions%20Supervised%20Fine-Tuning%20with%20Human-Aligned%20Judgment.md) · tier 2 · paper · 2025
- [The PRISM Alignment Dataset: What Participatory, Representative and Individualised Human Feedback Reveals About the Subjective and Multicultural Alignment of Large Language Models](../sources/AI%20policy%20and%20governance/2026-10-12/The%20PRISM%20Alignment%20Dataset.md) · tier 2 · paper · 2024
- [Beyond Preferences: Learning Alignment Principles Grounded in Human Reasons and Values](../sources/AI%20policy%20and%20governance/2026-10-12/Beyond%20Preferences%20-%20Learning%20Alignment%20Principles%20Grounded%20in%20Human%20Reasons%20and%20Values.md) · tier 3 · paper · 2026
- [Case Law Grounding: Using Precedents to Align Decision-Making for Humans and AI](../sources/AI%20policy%20and%20governance/2026-10-12/Case%20Law%20Grounding%20-%20Using%20Precedents%20to%20Align%20Decision-Making%20for%20Humans%20and%20AI.md) · tier 3 · paper · 2025
- [Checks and balances to empower citizens in an automated society](../sources/The%20field/2026-10-12/Checks%20and%20Balances%20to%20Empower%20Citizens%20in%20an%20Automated%20Society.md) · tier 3 · webpage · 2026
- [Claude’s values across models and languages](../sources/Epistemics%20and%20persuasion/2026-10-12/Claude's%20values%20across%20models%20and%20languages.md) · tier 3 · post · 2026
