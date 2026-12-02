---
type: topic
title: "Moderation labels, disagreement and benchmark validity"
areas: ["Epistemics and persuasion"]
updated: 2026-10-16
written-by: "gpt-6 (Codex)"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Moderation labels, disagreement and benchmark validity

**Scope.** Annotation values, human and model disagreement, synthetic raters, functional tests and benchmark validation. Deployed moderation, disparities, appeals and user outcomes remain in [[Automated content moderation and harm labelling]].

## Overview

- **Sap et al. collect perceived offensiveness rather than prescribing a single toxicity definition.** DICES likewise retains expert–crowd disagreement. [Sap 2022 f1](../sources/Epistemics%20and%20persuasion/2026-10-12/Annotators%20with%20Attitudes%20-%20Whose%20Toxicity%20Labels.md)
- **HateCheck covers constructed clear-cut functional cases.** Passing those tests is a bounded diagnostic result. [HateCheck f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-12/HateCheck%20-%20Diagnostic%20Coverage%20Is%20Not%20Deployment%20Reliability.md)
- **The follow-up HateCheck study finds test training can hurt ordinary-test performance.** Benchmark gains and task generalization are distinct. [Checking HC f2](../sources/Epistemics%20and%20persuasion/2026-10-12/Checking%20HateCheck%20-%20Training%20Gains%20and%20Transfer%20Failures.md)

## Facts

**Whose labels: annotators, disagreement and synthetic raters**

| Fact | Sources | How well established |
|---|---|---|
| **Toxicity labels record perceptions.** Sap et al. collected perceived offensiveness and racism "instead of imposing prescriptive definitions"; second-study attitude scales were picked because they correlated "best with toxicity in our" first study. | [Sap 2022 f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-12/Annotators%20with%20Attitudes%20-%20Whose%20Toxicity%20Labels.md) | NAACL 2022; two observational online studies. Choosing scales by their correlation with the outcome limits independent validation |
| **Experts and crowds disagree on a third of safety labels.** DICES expert labels differ from the "crowd majority vote label in 34% examples": 30% expert-unsafe and crowd-safe, 4% the reverse. Analyses use 104 US raters each rating 350 conversations, after 19 of 123 were excluded. | [DICES f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-12/DICES%20-%20Diverse%20Safety%20Ratings%20and%20Aggregation%20Choices.md) | NeurIPS 2023 dataset, mostly Google Research. Adversarial conversations and deliberately sampled demographics; disagreement is not an adjudicated error rate |
| **PluriHarms is built to draw out disagreement.** 150 prompts chosen to "over-sample intermediate harm levels"; 100 US Prolific raters rated all 150. | [PluriHarms f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-12/PluriHarms%20-%20Predicting%20Individual%20Harm%20Judgments.md) | ICLR 2026; authors' own benchmark. Selection means it cannot estimate how common disagreement is |
| **Predicting individual raters works mostly for raters already seen.** DEM-MoE predicts a "scalar rating per annotator–item pair"; content is held out, but 92%, 91%, 85%, 40% and 87% of test annotators (offensiveness, politeness, safety, toxicity, PCC) also appear in training. | [Xu f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-12/Modeling%20Annotator%20Disagreement%20-%20Synthetic%20Perspectives%20Are%20Not%20Representation.md) | ACL 2026; authors' own architecture |
| **LLM personas are weak stand-ins for DICES raters.** Persona–human correlation: GPT-5 ρ = 0.43, GPT-4o Mini 0.23; the doubly robust estimator kept valid coverage only "for ρ ≥ .65 on both PRISM and DICES". | [Guerdan f5, f7](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Doubly-Robust%20LLM-as-a-Judge%20-%20Externally%20Valid%20Estimation%20with%20Imperfect%20Personas.md) | ICLR 2026 preprint; DICES used as 300 conversations × 25 ratings with sampling bias induced artificially |
| **Group precedents reproduce group labels.** Decisions grounded in a group's past cases were "significantly more accurately aligned to ground truth in 4 out of 5 groups", where ground truth was that group's own behaviour. | [Case law f1, f3, f4](../sources/AI%20policy%20and%20governance/2026-10-12/Case%20Law%20Grounding%20-%20Using%20Precedents%20to%20Align%20Decision-Making%20for%20Humans%20and%20AI.md) | ACM CI 2025; 60 Prolific and 35 Reddit participants; agreement with a group, not correctness |
| **Model instability is a separate source of arbitrariness.** Forty ToxiGen classifiers were fine-tuned from one architecture with only the "random seed" changed; they disagree even on items where "human annotators unanimously agree". The note's Summary gives 34.2% any-pair arbitrariness versus 8.3% average pairwise disagreement, two different quantities. | [Arbitrariness f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-13/Algorithmic%20Arbitrariness%20in%20Content%20Moderation.md) | arXiv preprint (2024); RoBERTa-era models, binary benchmarks. Only f1–f2 checked; the 34.2%/8.3% figures are unaudited draft reading |
| **Datasets rarely encode what platform rules turn on.** Of 42 dataset papers, 20 "explicitly mentioned intent", 15 provide context and 3 combine context, intent and target. | [Intent f1](../sources/Epistemics%20and%20persuasion/2026-10-13/The%20unappreciated%20role%20of%20intent%20in%20algorithmic%20moderation%20of%20abusive%20content%20on%20social%20media.md) | HKS Misinformation Review 2025; counts what papers document, not what annotators actually saw; English only, literature to early 2024 |

**Benchmarks, functional tests and LLM moderators**

| Fact | Sources | How well established |
|---|---|---|
| **HateCheck: 29 functional tests of clear-cut cases.** Chosen from 59 candidates with input from 21 staff at 16 NGOs; ambiguous contexts excluded to keep "test cases with clear gold standard"; 3,901 cases, 173 removed, 3,728 kept, five annotators each. | [HateCheck f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-12/HateCheck%20-%20Diagnostic%20Coverage%20Is%20Not%20Deployment%20Reliability.md) | ACL 2021; short constructed English cases. Historical commercial-product scores not checked |
| **Training on the test helps on the test and hurts on the task.** After fine-tuning on HateCheck, "Macro F1 scores decreases significantly" on ordinary test sets (the error is the source's); the fall on held-out functionality classes was "statistically insignificant". | [Checking HC f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-12/Checking%20HateCheck%20-%20Training%20Gains%20and%20Transfer%20Failures.md) | 2022 workshop paper; independent of HateCheck's authors; two corpora |
| **LLM-written tests: hatefulness labels usable, functional labels not.** GPT-3.5 generates, an NLI model filters; human agreement on which functionality a case tests was κ = .05, on hatefulness .63. | [GPT-HateCheck f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-12/GPT-HateCheck%20-%20Synthetic%20Diversity%20and%20Validation%20Limits.md) | LREC-COLING 2024; authors' own dataset; model comparison unchecked |
| **Identity substitution isolates the target group.** 333 templates × 7 = 2,331 examples; Llama Guard 3 (1B, 8B) tested on its hate category only. | [Jin 2025 f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-12/Disentangling%20Hate%20Across%20Target%20Identities.md) | NAACL 2025; synthetic; the Llama Guard results themselves were not checked |
| **The literature is mostly benchmarking.** 99 of 168 algorithm papers (58.9%) focus on benchmarking. | [Intent f2](../sources/Epistemics%20and%20persuasion/2026-10-13/The%20unappreciated%20role%20of%20intent%20in%20algorithmic%20moderation%20of%20abusive%20content%20on%20social%20media.md) | Review count to early 2024 |
| **Policy-conditioned labelling (CoPE).** A Gemma 2 9B LoRA adapter emits a "single token" judgment given content and a written policy. Internal harassment F1 .73, "worse" than its other harm areas; Ethos F1 .84, matching GPT-4o. | [CoPE f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-13/CoPE%20A%20Small%20Language%20Model%20for%20Steerable%20and%20Scalable%20Content%20Labeling.md) | Developer preprint (Zentropi, a moderation vendor); no test counts, intervals or fairness audit (note's Methods) |
| **Practitioners doubt benchmark metrics.** Goldberg et al. write that because benchmark datasets do not represent particular spaces, "typical evaluation metrics like AUC - ROC say little about the actual quality of LLMs as applied for a given community", and that LLM-based nudges "can also be biased towards certain styles of language that are better represented in LLMs, subsequently disadvantaging underrepresented groups". | [digital public squares f2](../sources/Epistemics%20and%20persuasion/2026-10-13/AI%20and%20the%20future%20of%20digital%20public%20squares.md); full text §§3.3–3.4, pp. 25–26 | Peer-reviewed position paper from an expert convening; expert judgment, not measurement. Jigsaw funded publication |

## Views

| Who | View | Weight | Source |
|---|---|---|---|
| Sap, Choi, Smith and co-authors (2019, 2022) | Contextualise labels and keep social variation rather than issue opaque aggregate decisions; dialect disparities stem partly from annotators' insensitivity. | NLP domain experts | [Sap 2022 v1](../sources/Epistemics%20and%20persuasion/2026-10-12/Annotators%20with%20Attitudes%20-%20Whose%20Toxicity%20Labels.md), [Sap 2019 v1](../sources/Epistemics%20and%20persuasion/2026-10-12/The%20Risk%20of%20Racial%20Bias%20in%20Hate%20Speech%20Detection.md) |
| Aroyo et al. (mostly Google Research) | Keep demographic disagreement rather than collapse it into one safety label. | Dataset builders; does not settle whose judgment governs | [DICES v1](../sources/Epistemics%20and%20persuasion/2026-10-12/DICES%20-%20Diverse%20Safety%20Ratings%20and%20Aggregation%20Choices.md) |
| Li, Mire, Fleisig, Pyatkin, Collins, Sap, Levine | Model disagreement and predict individual harm judgments. | Own benchmark | [PluriHarms v1](../sources/Epistemics%20and%20persuasion/2026-10-12/PluriHarms%20-%20Predicting%20Individual%20Harm%20Judgments.md) |
| Xu, Derricks, Earl, Jurgens; Guerdan et al. | Synthetic perspectives and LLM personas supplement human raters; they do not replace them. | Own methods; DICES is Guerdan's only real-rating test | [Xu v1](../sources/Epistemics%20and%20persuasion/2026-10-12/Modeling%20Annotator%20Disagreement%20-%20Synthetic%20Perspectives%20Are%20Not%20Representation.md), [Guerdan v1](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Doubly-Robust%20LLM-as-a-Judge%20-%20Externally%20Valid%20Estimation%20with%20Imperfect%20Personas.md) |
| Chen and Zhang | Precedents should complement written rules. | Own method; small samples | [Case law v1](../sources/AI%20policy%20and%20governance/2026-10-12/Case%20Law%20Grounding%20-%20Using%20Precedents%20to%20Align%20Decision-Making%20for%20Humans%20and%20AI.md) |
| Gomez, Machado, Paes, Calmon | Seed-dependent moderation decisions violate procedural and expression rights; audit stability across training runs. | Normative and legal argument on a controlled demonstration | [Arbitrariness v1, v2](../sources/Epistemics%20and%20persuasion/2026-10-13/Algorithmic%20Arbitrariness%20in%20Content%20Moderation.md) |
| Wang, Koneru, Venkit, Frischmann, Rajtmajer | Align detection with policy: contextual annotation, policy-aware models, community feedback, reflective friction. | Peer-reviewed review; combined intervention not tested | [Intent v1](../sources/Epistemics%20and%20persuasion/2026-10-13/The%20unappreciated%20role%20of%20intent%20in%20algorithmic%20moderation%20of%20abusive%20content%20on%20social%20media.md) |
| Röttger, Vidgen et al.; Luz de Araujo and Roth | Functional tests have only negative predictive power; challenge-set gains can coexist with worse ordinary performance. | Test builders; an independent check | [HateCheck v1](../sources/Epistemics%20and%20persuasion/2026-10-12/HateCheck%20-%20Diagnostic%20Coverage%20Is%20Not%20Deployment%20Reliability.md), [Checking HC v1](../sources/Epistemics%20and%20persuasion/2026-10-12/Checking%20HateCheck%20-%20Training%20Gains%20and%20Transfer%20Failures.md) |
| Jin, Wanner and co-authors | LLM-generated tests add diversity and realism; emotion and identity mentions expose detector weaknesses. | Own datasets; their κ = .05 undercuts the first claim | [GPT-HateCheck v1](../sources/Epistemics%20and%20persuasion/2026-10-12/GPT-HateCheck%20-%20Synthetic%20Diversity%20and%20Validation%20Limits.md), [Jin 2025 v1](../sources/Epistemics%20and%20persuasion/2026-10-12/Disentangling%20Hate%20Across%20Target%20Identities.md) |
| Chakrabarti, Willner et al. | Editing policies can replace retraining classifiers and support community autonomy. | Vendor self-evaluation; adoption, legitimacy and savings unmeasured | [CoPE v1](../sources/Epistemics%20and%20persuasion/2026-10-13/CoPE%20A%20Small%20Language%20Model%20for%20Steerable%20and%20Scalable%20Content%20Labeling.md) |
| Goldberg and 26 co-authors | Keep human moderators and communities in the loop; AI "should not be thought of as wholesale replacement" for community moderation; pay moderators. Agreement, civility and engagement are selection signals, not success measures. | Convening of builders and advocates (Jigsaw-funded); a map, not a ranking | [digital public squares v1, v2](../sources/Epistemics%20and%20persuasion/2026-10-13/AI%20and%20the%20future%20of%20digital%20public%20squares.md); full text §3.3 |

## Contradictions

- **GPT-HateCheck against its own validation.** "Better" tests ([GPT-HateCheck v1](../sources/Epistemics%20and%20persuasion/2026-10-12/GPT-HateCheck%20-%20Synthetic%20Diversity%20and%20Validation%20Limits.md)) versus functionality agreement κ = .05. Trust the κ.

## Key numbers

- DICES expert versus crowd-majority disagreement: 34% (30% expert-unsafe/crowd-safe, 4% reverse); 104 of 123 raters analysed ([DICES f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-12/DICES%20-%20Diverse%20Safety%20Ratings%20and%20Aggregation%20Choices.md)).

- Persona–human correlation on DICES: GPT-5 0.43, GPT-4o Mini 0.23; valid coverage needs ρ ≥ .65 ([Guerdan f7](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Doubly-Robust%20LLM-as-a-Judge%20-%20Externally%20Valid%20Estimation%20with%20Imperfect%20Personas.md)).

- Dataset papers: 20 of 42 mention intent, 3 combine context, intent and target; algorithm papers: 99 of 168 benchmark-focused ([Intent f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-13/The%20unappreciated%20role%20of%20intent%20in%20algorithmic%20moderation%20of%20abusive%20content%20on%20social%20media.md)).

- GPT-HateCheck agreement: functionality κ = .05, hatefulness .63 ([GPT-HateCheck f2](../sources/Epistemics%20and%20persuasion/2026-10-12/GPT-HateCheck%20-%20Synthetic%20Diversity%20and%20Validation%20Limits.md)).

## Open questions

- No `Q-` note in `20 knowledge/` bears on this topic.
- Do current LLM moderators (Llama Guard, CoPE, frontier-model moderation endpoints) still over-flag AAE and disclosures of racism, measured as removals on live traffic rather than flags on collected posts?
- Does filtering harm viewers on mobile, over longer periods, and does any harm outweigh benefits to the targets of abuse?
- When experts and crowds disagree, whose labels should a rule follow, and does personalised harm prediction help or fragment the rules?
- Can synthetic perspectives predict raters they have never seen?
- Does the Facebook adherence effect mean less harm or conformity to the classifier?
- Do training-run instability and policy-conditioning (CoPE) interact: does a steerable labeller still flip on unanimous items?
- Does friction-based appeals triage deter legitimate appellants disproportionately, and does AI writing help erase effort as a sincerity signal?

## Gaps

The source-specific assumptions, samples and observation windows remain attached to the transferred claims. This organizing pass read source notes rather than independently re-verifying primary documents. See [[Automated content moderation and harm labelling]] for adjacent evidence and questions.

## Sources

- [AI and the future of digital public squares](../sources/Epistemics%20and%20persuasion/2026-10-13/AI%20and%20the%20future%20of%20digital%20public%20squares.md) · tier 1 · paper · 2026
- [Annotators with Attitudes: How Annotator Beliefs And Identities Bias Toxic Language Detection](../sources/Epistemics%20and%20persuasion/2026-10-12/Annotators%20with%20Attitudes%20-%20Whose%20Toxicity%20Labels.md) · tier 1 · paper · 2022
- [Checking HateCheck: a cross-functional analysis of behaviour-aware learning for hate speech detection](../sources/Epistemics%20and%20persuasion/2026-10-12/Checking%20HateCheck%20-%20Training%20Gains%20and%20Transfer%20Failures.md) · tier 1 · paper · 2022
- [DICES Dataset: Diversity in Conversational AI Evaluation for Safety](../sources/Epistemics%20and%20persuasion/2026-10-12/DICES%20-%20Diverse%20Safety%20Ratings%20and%20Aggregation%20Choices.md) · tier 1 · paper · 2023
- [GPT-HateCheck: Can LLMs Write Better Functional Tests for Hate Speech Detection?](../sources/Epistemics%20and%20persuasion/2026-10-12/GPT-HateCheck%20-%20Synthetic%20Diversity%20and%20Validation%20Limits.md) · tier 1 · paper · 2024
- [HateCheck: Functional Tests for Hate Speech Detection Models](../sources/Epistemics%20and%20persuasion/2026-10-12/HateCheck%20-%20Diagnostic%20Coverage%20Is%20Not%20Deployment%20Reliability.md) · tier 1 · paper · 2021
- [Modeling Annotator Disagreement with Demographic-Aware Experts and Synthetic Perspectives](../sources/Epistemics%20and%20persuasion/2026-10-12/Modeling%20Annotator%20Disagreement%20-%20Synthetic%20Perspectives%20Are%20Not%20Representation.md) · tier 1 · paper · 2026
- [PluriHarms: Benchmarking the Full Spectrum of Human Judgments on AI Harm](../sources/Epistemics%20and%20persuasion/2026-10-12/PluriHarms%20-%20Predicting%20Individual%20Harm%20Judgments.md) · tier 1 · paper · 2026
- [The Risk of Racial Bias in Hate Speech Detection](../sources/Epistemics%20and%20persuasion/2026-10-12/The%20Risk%20of%20Racial%20Bias%20in%20Hate%20Speech%20Detection.md) · tier 1 · paper · 2019
- [What the #?*!: Disentangling Hate Across Target Identities](../sources/Epistemics%20and%20persuasion/2026-10-12/Disentangling%20Hate%20Across%20Target%20Identities.md) · tier 1 · paper · 2025
- [Algorithmic Arbitrariness in Content Moderation](../sources/Epistemics%20and%20persuasion/2026-10-13/Algorithmic%20Arbitrariness%20in%20Content%20Moderation.md) · tier 2 · paper · 2024
- [CoPE: A Small Language Model for Steerable and Scalable Content Labeling](../sources/Epistemics%20and%20persuasion/2026-10-13/CoPE%20A%20Small%20Language%20Model%20for%20Steerable%20and%20Scalable%20Content%20Labeling.md) · tier 2 · paper · 2025
- [Doubly-Robust LLM-as-a-Judge: Externally Valid Estimation with Imperfect Personas](../sources/AI%20capabilities%20and%20trajectory/2026-10-12/Doubly-Robust%20LLM-as-a-Judge%20-%20Externally%20Valid%20Estimation%20with%20Imperfect%20Personas.md) · tier 2 · paper · 2025
- [The unappreciated role of intent in algorithmic moderation of abusive content on social media](../sources/Epistemics%20and%20persuasion/2026-10-13/The%20unappreciated%20role%20of%20intent%20in%20algorithmic%20moderation%20of%20abusive%20content%20on%20social%20media.md) · tier 2 · article · 2025
- [Case Law Grounding: Using Precedents to Align Decision-Making for Humans and AI](../sources/AI%20policy%20and%20governance/2026-10-12/Case%20Law%20Grounding%20-%20Using%20Precedents%20to%20Align%20Decision-Making%20for%20Humans%20and%20AI.md) · tier 3 · paper · 2025
