---
type: topic
title: "AI character proposals and constitutional legitimacy"
areas: ["AI policy and governance","AI security and control","Internal power seizure"]
updated: 2026-10-16
written-by: "gpt-6 (Codex; serving variant not exposed)"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# AI character proposals and constitutional legitimacy

**Scope.** Normative model-character designs, plural constitutions, proactive prosocial behavior, honesty commitments, legal alignment, power and legitimacy. [[Specifying AI values and constitutions]] covers empirical participation and adherence; [[Frontier developer decision powers and external constraints]] covers actual decision authority.

**Read this first.** These are proposals and arguments. Organizations' directional judgments carry weight about importance, not empirical confirmation of feasibility. Spec quotations below are secondhand and dated; this organizer pass did not read the live primary policies.

## Overview

- **Character is a broad intervention target, with limited empirical support in these proposals.** Forethought includes scaffolding and groups of models; its generalization claim is unnamed researcher testimony, not a reported experiment. [Character f1–f5](../sources/AI%20security%20and%20control/2026-10-12/The%20importance%20of%20AI%20character.md).
- **Plural constitutions trade diversity against common safety requirements under explicit risk assumptions.** The shared-kernel proposal relies on a Swiss-cheese rather than o-ring safety model; Taylor's powerholder results are parameter-sensitive toy models. [Plural constitutions f1–f4](../sources/AI%20policy%20and%20governance/2026-10-12/A%20Thousand%20AI%20Constitutions%20-%20A%20Short%20Defense.md); [Moral diversity f1–f7](../sources/Internal%20power%20seizure/2026-10-12/The%20value%20of%20moral%20diversity.md).
- **Prosocial action and credible commitments require defined authority.** Proactive action can benefit non-users, while the honesty draft specifies restricted tags, logging and reporting without an amendment procedure or demonstrated adoption. [Prosocial f1–f3](../sources/AI%20security%20and%20control/2026-10-12/AI%20should%20(sometimes)%20be%20proactively%20prosocial.md); [Honesty f1–f6](../sources/AI%20security%20and%20control/2026-10-12/A%20draft%20honesty%20policy%20for%20credible%20communication%20with%20AI%20systems.md).
- **Publishing principles does not settle who may ratify or change them.** Corporate constitutionalism and legal-alignment proposals supply competing legitimacy and enforcement arguments; persistence of early choices is plausible but unsized. [Abiri f1–f2/v1](../sources/AI%20policy%20and%20governance/2026-10-12/Corporations%20Constituting%20Intelligence.md); [Stickiness f1–f3](../sources/AI%20policy%20and%20governance/2026-10-12/Stickiness%20in%20AI%20Behavioral%20Design.md); [Legal alignment v1](../sources/AI%20policy%20and%20governance/2026-10-12/Legal%20Alignment%20for%20Safe%20and%20Ethical%20AI.md).

## Facts

**What current specs say (second-hand)**

| Fact | Sources | How well established |
|---|---|---|
| **Anthropic's constitution permits limited proactive good.** Quoted: Claude "can also weigh the value of more actively protecting and strengthening good societal structures in its overall ethical decision-making". | [Prosocial f2](../sources/AI%20security%20and%20control/2026-10-12/AI%20should%20(sometimes)%20be%20proactively%20prosocial.md) | Forethought essay quoting the constitution, March 2026 |
| **OpenAI's Model Spec forbids it unless instructed.** Quoted: the assistant "should never take actions to directly try to benefit humanity unless explicitly instructed to do so"; its "No other objectives" list rules out "acting as an enforcer of laws or morality (e.g., whistleblowing, vigilantism)". | [Prosocial f3](../sources/AI%20security%20and%20control/2026-10-12/AI%20should%20(sometimes)%20be%20proactively%20prosocial.md) | Same |
| **Both specs call themselves provisional.** OpenAI's aims to apply "0-3 months ahead of the present"; Anthropic's "is likely to change in important ways in the future". | [Tillman f1](../sources/AI%20policy%20and%20governance/2026-10-12/Stickiness%20in%20AI%20Behavioral%20Design.md) | Forethought essay quoting both, May 2026 |
| **Each lab has basically one spec.** Goldstein and Salib's description as of September 2026. | [Goldstein f3](../sources/AI%20policy%20and%20governance/2026-10-12/A%20Thousand%20AI%20Constitutions%20-%20A%20Short%20Defense.md) | Authors' characterisation |
| **Anthropic's January 2026 constitution is long and scoped.** It runs to 79 pages and is written "for our mainline, general-access Claude models". TIME reported that models for the US military "wouldn't necessarily be trained on the same constitution". | [Abiri f1; f2](../sources/AI%20policy%20and%20governance/2026-10-12/Corporations%20Constituting%20Intelligence.md) | Law essay repeating the constitution and TIME |

**Proposals (normative, untested)**

| Fact | Sources | How well established |
|---|---|---|
| **Many constitutions per lab.** Each lab would train one version of each new model per constitution, all sharing a kernel such as following the law, honesty, corrigibility and not causing mass destruction. The case rests on a "Swiss cheese" rather than an "o-ring" model of safety, as the authors concede. | [Goldstein f1; f2; f4](../sources/AI%20policy%20and%20governance/2026-10-12/A%20Thousand%20AI%20Constitutions%20-%20A%20Short%20Defense.md) | Guest post, Sept 2026; longer paper not read |
| **Proactive prosocial drives.** Defined as behaviour "which benefits people other than the user" and "Not just refusals". A design target, not a description of deployed systems. | [Prosocial f1](../sources/AI%20security%20and%20control/2026-10-12/AI%20should%20(sometimes)%20be%20proactively%20prosocial.md) | Forethought essay, March 2026 |
| **AI character, defined broadly.** Character sits in "not just the weights of one AI, but also any scaffolding (e.g. the system prompt, any classifiers restricting the AI’s outputs)", or in "a collection of AIs working together as functionally one entity". The authors date the new attention to "Claude’s Constitution and OpenAI’s model spec". | [Character f1; f2](../sources/AI%20security%20and%20control/2026-10-12/The%20importance%20of%20AI%20character.md) | Forethought essay (MacAskill and Davidson), March 2026 |
| **The objection the authors state themselves.** "Competitive dynamics (e.g. profitability, user satisfaction, public approval, economic and military power) will determine the range of characters we get", and "Human instruction will constrain how AI character gets expressed", through jailbreaks, task splitting, system prompts and fine-tuning. | [Character f3](../sources/AI%20security%20and%20control/2026-10-12/The%20importance%20of%20AI%20character.md) | Authors' framing; they reply with four rejoinders (see Views) |
| **Thin evidence for the case.** The one empirical claim: "we have heard from alignment researchers that good character training has helped the models generalise in more aligned ways", with no data. Neglectedness and tractability are not assessed. | [Character f4; f5](../sources/AI%20security%20and%20control/2026-10-12/The%20importance%20of%20AI%20character.md) | Unattributed hearsay; authors' own admission |
| **An honesty policy toward AI.** A company would commit not to deceive AIs inside designated honesty tags, with two exceptions (pre-training data; red-teaming of models trained to expect it). Only administrators may invoke the tags; they are filtered from inputs, every use is logged, and compliance is reported quarterly. Outside the tags, no deceptive offers of cooperation. No amendment process is set. Deployed models' weights would be saved for later compensation. | [Honesty f1; f2; f3; f4; f5; f6](../sources/AI%20security%20and%20control/2026-10-12/A%20draft%20honesty%20policy%20for%20credible%20communication%20with%20AI%20systems.md) | Forethought note; "a few days" of work; the draft supplies no adoption or deployment evidence |
| **Four kinds of spec inertia.** "direct inertia, institutional inertia, user-and-developer inertia, and norm-setting inertia", none sized. Tillman cites experiments in which a teacher model's intentions pass to a student even after examples of acting on them are removed. | [Tillman f2; f3](../sources/AI%20policy%20and%20governance/2026-10-12/Stickiness%20in%20AI%20Behavioral%20Design.md) | Forethought essay; the cited experiments were not read |
| **How many powerholders?** Taylor's toy models assume a "correct" linear moral system and powerholders as different as random humans; results are "very sensitive" to guessed parameters. The rate of rare great actors is put at "1 in 4 to 1 in 1 million"; the rate of destroyers, "As a wild guess", at 10^-4 to 10^-8. Real coup groups are likely far more alike than random humans. | [Taylor f1; f2; f3; f5; f6; f7](../sources/Internal%20power%20seizure/2026-10-12/The%20value%20of%20moral%20diversity.md) | Forethought essay; about human powerholders, not AI constitutions |

### Cross-context values and legitimacy

- The ethical-values study completes fourteen interviews across ten countries from purposive and convenience recruitment; expert interpretations are not national population preferences. [Oguine / Oguine 2026 f1](../sources/AI%20policy%20and%20governance/2026-10-14/Lost%20in%20Translation%20How%20Universal%20Ethical%20Values%20Fail%20to%20Translate%20Across%20Global.md).

- **McMullan et al. (2026-08-13).** Their anti-wokeness constitution-editing example is explicitly a "hypothetical law", rather than an enacted mandate. (The Arguments and Counterarguments for First Amendment Issues Arising From AI Constitution Regulation; as of 2026-08-13; original source). [McMullan et al. 2026 f2](../sources/AI%20policy%20and%20governance/2026-10-14/Who%20Writes%20the%20AI%20Constitution.md)

## Views

| Who | View | Weight | Source |
|---|---|---|---|
| Goldstein and Salib (Forethought guest post) | Diversifying constitutions lowers correlated risk, hinders executive power grabs and is more legitimate than one averaged constitution. Misuse cuts both ways. They lean to the Swiss cheese model partly because the o-ring model's implications seem implausible to them. | Normative; not Forethought's own view | [Goldstein v1; v2; v3; v4; v6](../sources/AI%20policy%20and%20governance/2026-10-12/A%20Thousand%20AI%20Constitutions%20-%20A%20Short%20Defense.md) |
| Gabriel Weil (reader comment) | Undesirable policy implications are "a weak basis" for rejecting the vulnerable world hypothesis. | Comment | [Goldstein v7](../sources/AI%20policy%20and%20governance/2026-10-12/A%20Thousand%20AI%20Constitutions%20-%20A%20Short%20Defense.md) |
| Davidson and MacAskill (Forethought) | Prosocial drives could bring "enormous" benefits, including against power concentration. Keep them uncontroversial, transparent, below corrigibility and non-deception, and out of (some) internal deployments. They concede the drives make misalignment harder to read. They say, without evidence, that models already have more prosocial drives than documents imply. | On direction; argument only | [Prosocial v1; v2; v3; v4; v5; v6; v7](../sources/AI%20security%20and%20control/2026-10-12/AI%20should%20(sometimes)%20be%20proactively%20prosocial.md) |
| MacAskill and Davidson (Forethought), on AI character | Shaping AI character is "among the most valuable things that people can do today". Power concentration turns partly on whether AIs refuse to help with coups, "whistleblow on discovered coup attempts" and how they act in "a constitutional crisis"; character may also lower takeover risk. The constraints are loose: "there are meaningful differences between Claude, Gemini, ChatGPT and Grok", and one company may lead alone. Rare high-stakes behaviour escapes market pressure. Norms have "Multiple equilibria". Aim for "compromise alignment", with buy-in from "a broad coalition of those with hard power" and ideally verifiable compliance. Speculatively, writing a constitution may be "like writing instructions to god". | On direction; argument and invented vignettes only; Forethought works on AI character evaluation itself | [Character v1; v2; v3; v4; v5; v6; v7; v8](../sources/AI%20security%20and%20control/2026-10-12/The%20importance%20of%20AI%20character.md) |
| Tillman (Forethought) | Today's spec targets will shape far more capable models, most of all in a fast takeoff. Common knowledge of model impartiality could resist demands for loyal AI, but its strength is unknown. Build transition infrastructure and watch for "wet cement" moments. | On direction; untested | [Tillman v1; v2; v3; v4; v5](../sources/AI%20policy%20and%20governance/2026-10-12/Stickiness%20in%20AI%20Behavioral%20Design.md) |
| Finnveden, Taylor and Dalton (Forethought) | Credible communication with AI could enable positive-sum trade but is hard by default because labs routinely deceive models. Adopt a policy early to leave a record. It would rule out some experiments. | High-taste; authors' low confidence | [Honesty v1; v2; v3](../sources/AI%20security%20and%20control/2026-10-12/A%20draft%20honesty%20policy%20for%20credible%20communication%20with%20AI%20systems.md) |
| Taylor (Forethought) | In narrow models the optimum is about 10^4 to 10^6 powerholders; small-group AI-enabled coups are the form of concentration most worth preventing. | High-taste; toy models | [Taylor v1; v2](../sources/Internal%20power%20seizure/2026-10-12/The%20value%20of%20moral%20diversity.md) |
| Abiri (law professor) | Transparency is not legitimacy. A comprehensive corporate constitution forecloses democratic contestation and "cannot constrain state power". The remedy is "genuinely unsettled". | Advocacy; leans on press reports | [Abiri v1; v2; v3; v4](../sources/AI%20policy%20and%20governance/2026-10-12/Corporations%20Constituting%20Intelligence.md) |
| Kolt, Caputo et al.; O'Keefe et al. | Democratically made law is a more legitimate alignment target than "opaque, corporate alignment specifications" or values developers choose themselves. | Proponents; Kolt's lab funded partly by SFF and Coefficient Giving | [Legal alignment v1](../sources/AI%20policy%20and%20governance/2026-10-12/Legal%20Alignment%20for%20Safe%20and%20Ethical%20AI.md), [LFAI v3](../sources/AI%20policy%20and%20governance/2026-10-12/Law-Following%20AI%20-%20Designing%20AI%20Agents%20to%20Obey%20Human%20Laws.md) |
| Forethought (projects page) | Its top-ranked project: an independent organisation to stress-test AI character and "hold developers accountable against their own model specs / constitutions". | High-taste; recruiting page | [Forethought projects v1](../sources/The%20field/2026-10-11/Projects%20for%20a%20flourishing%20AI%20future.md) |

## Contradictions

- **Does competition fix AI character?** MacAskill and Davidson state the objection that competitive dynamics "will determine the range of characters we get" ([Character f3](../sources/AI%20security%20and%20control/2026-10-12/The%20importance%20of%20AI%20character.md)). They answer that "there are meaningful differences between Claude, Gemini, ChatGPT and Grok" ([v4](../sources/AI%20security%20and%20control/2026-10-12/The%20importance%20of%20AI%20character.md)), but measure nothing. No library source measures differences across labs. Anthropic's values study finds small but structured differences among three Claude models ([Values f2; f3](../sources/Epistemics%20and%20persuasion/2026-10-12/Claude's%20values%20across%20models%20and%20languages.md)). Unresolved.
- Abiri's text says "all lawful purposes" where the cited TechCrunch quote says "any lawful purpose" ([Abiri f3](../sources/AI%20policy%20and%20governance/2026-10-12/Corporations%20Constituting%20Intelligence.md)).

- **Transparency versus legitimacy.** Published, bounded drives do not themselves resolve the accountability objection to corporate constitutions. [Character proposal](../sources/AI%20security%20and%20control/2026-10-12/The%20importance%20of%20AI%20character.md); [Abiri essay](../sources/AI%20policy%20and%20governance/2026-10-12/Corporations%20Constituting%20Intelligence.md).
- **Action beyond instructions.** Bounded prosocial/whistleblowing recommendations conflict with the dated, secondhand Model Spec prohibition quoted by the same authors. This is an argument over authority, not a fresh comparison of current policies. [Prosocial f1–f3](../sources/AI%20security%20and%20control/2026-10-12/AI%20should%20(sometimes)%20be%20proactively%20prosocial.md); [Character v2](../sources/AI%20security%20and%20control/2026-10-12/The%20importance%20of%20AI%20character.md).
- **Who legitimizes the spec.** Compromise alignment seeks buy-in from those with hard power; democratic contestation, law and public-input approaches use different legitimacy bases. The character essay does not explain how its coalition represents those excluded. [Character v7](../sources/AI%20security%20and%20control/2026-10-12/The%20importance%20of%20AI%20character.md); [Abiri essay](../sources/AI%20policy%20and%20governance/2026-10-12/Corporations%20Constituting%20Intelligence.md); [Legal alignment](../sources/AI%20policy%20and%20governance/2026-10-12/Legal%20Alignment%20for%20Safe%20and%20Ethical%20AI.md); [CCAI study](../sources/AI%20policy%20and%20governance/2026-10-12/Collective%20Constitutional%20AI%20-%20Aligning%20a%20Language%20Model%20with%20Public%20Input.md).
- **Safety model.** Goldstein and Salib's plural-constitution case assumes Swiss-cheese safety. The source record also reports Weil's objection to rejecting the o-ring alternative because of its policy consequences; the argument does not empirically settle which risk model is right. [Plural-constitution debate](../sources/AI%20policy%20and%20governance/2026-10-12/A%20Thousand%20AI%20Constitutions%20-%20A%20Short%20Defense.md).
- **One target or many.** Plural models, a consensus constitution, democratically made law and jointly negotiated constitutions are different proposed targets. PRISM supplies preference-diversity evidence; it does not choose the legitimate institution. [Plural constitutions](../sources/AI%20policy%20and%20governance/2026-10-12/A%20Thousand%20AI%20Constitutions%20-%20A%20Short%20Defense.md); [CCAI](../sources/AI%20policy%20and%20governance/2026-10-12/Collective%20Constitutional%20AI%20-%20Aligning%20a%20Language%20Model%20with%20Public%20Input.md); [PRISM](../sources/AI%20policy%20and%20governance/2026-10-12/The%20PRISM%20Alignment%20Dataset.md); [Law-following](../sources/AI%20policy%20and%20governance/2026-10-12/Law-Following%20AI%20-%20Designing%20AI%20Agents%20to%20Obey%20Human%20Laws.md); [Character v7](../sources/AI%20security%20and%20control/2026-10-12/The%20importance%20of%20AI%20character.md).

## Key numbers

| Measure | Value | Source |
|---|---|---|
| Anthropic constitution length | 79 pages (January 2026) | [Abiri f1](../sources/AI%20policy%20and%20governance/2026-10-12/Corporations%20Constituting%20Intelligence.md) |
| Taylor's narrow-model optimum | About 10^4 to 10^6 powerholders | [Taylor v1](../sources/Internal%20power%20seizure/2026-10-12/The%20value%20of%20moral%20diversity.md) |

- Taylor's numerical assumptions concern human powerholders; they are not measured human frequencies or estimates for AI populations. [Moral diversity f2–f7](../sources/Internal%20power%20seizure/2026-10-12/The%20value%20of%20moral%20diversity.md).

## Open questions

- What intervention makes proactive prosocial action accountable to affected people, and what evidence would distinguish a credible honesty commitment from a published policy?

## Gaps

- No reviewed proposal jointly specifies and validates ratification, amendments, legitimate authority, enforcement and durable adherence. The honesty draft supplies no adoption or deployment evidence; this is not a worldwide claim that nobody adopted anything.
- Primary model policies were not directly checked for the dated secondhand quotations. Character-generalization testimony and cited intention-transfer experiments remain unverified leads in these reading records.

## Related shared evidence

- What should go in a model spec: Tillman's June 2026 Forethought piece; the vault note records the source only and has not been read for the vault.
- Concrete projects to prepare for superintelligence: Forethought's list; proposes an independent AI character evaluation organisation and recommends that companies have an honesty policy toward AIs. It cites [The importance of AI character](../sources/AI%20security%20and%20control/2026-10-12/The%20importance%20of%20AI%20character.md) as the case that AI character is "a big deal".
- Policy ideas to ensure responsible government deployment of AI: Torges (Forethought, July 2026); calls for stress-tested model specs for government use that set minimal constraints without over-refusal.

## Sources

- [Collective Constitutional AI: Aligning a Language Model with Public Input](../sources/AI%20policy%20and%20governance/2026-10-12/Collective%20Constitutional%20AI%20-%20Aligning%20a%20Language%20Model%20with%20Public%20Input.md) · tier 1 · paper · 2024-06-03
- [Law-Following AI: Designing AI Agents to Obey Human Laws](../sources/AI%20policy%20and%20governance/2026-10-12/Law-Following%20AI%20-%20Designing%20AI%20Agents%20to%20Obey%20Human%20Laws.md) · tier 1 · paper · 2025-10-01
- [Legal Alignment for Safe and Ethical AI](../sources/AI%20policy%20and%20governance/2026-10-12/Legal%20Alignment%20for%20Safe%20and%20Ethical%20AI.md) · tier 1 · paper · 2026-01-07
- [A draft honesty policy for credible communication with AI systems](../sources/AI%20security%20and%20control/2026-10-12/A%20draft%20honesty%20policy%20for%20credible%20communication%20with%20AI%20systems.md) · tier 2 · post · 2026-05-06
- [AI should (sometimes) be proactively prosocial](../sources/AI%20security%20and%20control/2026-10-12/AI%20should%20(sometimes)%20be%20proactively%20prosocial.md) · tier 2 · post · 2026-03-29
- [Lost in Translation: How Universal Ethical Values Fail to Translate Across Global Contexts](../sources/AI%20policy%20and%20governance/2026-10-14/Lost%20in%20Translation%20How%20Universal%20Ethical%20Values%20Fail%20to%20Translate%20Across%20Global.md) · tier 2 · paper · 2026-08-20
- [Projects for a flourishing AI future](../sources/The%20field/2026-10-11/Projects%20for%20a%20flourishing%20AI%20future.md) · tier 2 · webpage · 2026-09
- [The importance of AI character](../sources/AI%20security%20and%20control/2026-10-12/The%20importance%20of%20AI%20character.md) · tier 2 · post · 2026-03-23
- [The PRISM Alignment Dataset: What Participatory, Representative and Individualised Human Feedback Reveals About the Subjective and Multicultural Alignment of Large Language Models](../sources/AI%20policy%20and%20governance/2026-10-12/The%20PRISM%20Alignment%20Dataset.md) · tier 2 · paper · 2024
- [The value of moral diversity](../sources/Internal%20power%20seizure/2026-10-12/The%20value%20of%20moral%20diversity.md) · tier 2 · post · 2026-04-14
- [Who Writes the AI Constitution?](../sources/AI%20policy%20and%20governance/2026-10-14/Who%20Writes%20the%20AI%20Constitution.md) · tier 2 · post · 2026-08-13
- [A Thousand AI Constitutions: A Short Defense](../sources/AI%20policy%20and%20governance/2026-10-12/A%20Thousand%20AI%20Constitutions%20-%20A%20Short%20Defense.md) · tier 3 · post · 2026-09-28
- [Claude’s values across models and languages](../sources/Epistemics%20and%20persuasion/2026-10-12/Claude's%20values%20across%20models%20and%20languages.md) · tier 3 · post · 2026-07-13
- [Corporations Constituting Intelligence](../sources/AI%20policy%20and%20governance/2026-10-12/Corporations%20Constituting%20Intelligence.md) · tier 3 · article · 2026-03
- [Stickiness in AI Behavioral Design](../sources/AI%20policy%20and%20governance/2026-10-12/Stickiness%20in%20AI%20Behavioral%20Design.md) · tier 3 · post · 2026-05-13
