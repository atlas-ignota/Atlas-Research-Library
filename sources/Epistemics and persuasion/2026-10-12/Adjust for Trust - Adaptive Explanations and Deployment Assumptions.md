---
type: source
kind: paper
title: "Adjust for Trust: Mitigating Trust-Induced Inappropriate Reliance on AI Assistance"
author: ["Srinivasan, Tejas", "Thomason, Jesse"]
issued: 2026-03-22
publisher: "Proceedings of the 31st International Conference on Intelligent User Interfaces"
link: "http://dx.doi.org/10.1145/3742413.3789136"
accessed: "2026-10-12"
tier: 2
arxiv: "2502.13321v2"
doi: "10.1145/3742413.3789136"
license: "CC BY 4.0"
areas: ["Epistemics and persuasion"]
topics: ["Explanations and calibrated reliance on AI advice"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
imported-from: "dot 2026-10-12/Adjust for Trust - Adaptive Explanations and Deployment Assumptions.md"
csl-type: proceedings-article
oa-url: "https://doi.org/10.1145/3742413.3789136"
oa-version: "publishedVersion"
bib-checked: 2026-10-13
---

# Adjust for Trust: Mitigating Trust-Induced Inappropriate Reliance on AI Assistance

**Provenance.** Imported from the dot draft after two primary-source fact checks on 2026-10-12. Reading scope: Introduction, methods §§4.2–4.4, supporting-explanation procedure, discussion and limitations passages.

**Who is behind it.** University of Southern California authors; study authors manually checked explanations.

## Facts

- Most controlled studies used simulated advice. "Our user studies use a simulated AI assistant" (Section 4.2). As of 2026-01-26. This source is original for its own study, framework, or program description. [Source](https://arxiv.org/html/2502.13321v2). ^f1
- Supporting explanations imposed a 15-second decision delay. "15 seconds after the AI advice is shown" (Section 6.1.2). As of 2026-01-26. This source is original for its own study, framework, or program description. [Source](https://arxiv.org/html/2502.13321v2). ^f2

## Views

- The authors favor adapting explanations and pauses to reported trust, while warning against manipulative trust modeling. Confidence/weight is limited by the reading scope above. [Source](https://arxiv.org/html/2502.13321v2). ^v1

## Summary

**Import synthesis.** The following summary transforms the supplied dot draft and the checked passages; details explicitly attributed to the draft were not independently rechecked in this pass.

The paper studies adaptive interventions for inappropriate reliance on AI advice. Its main experiments use simulated assistants with controlled correctness and confidence, repeated decisions and immediate ground-truth feedback. The checked methods distinguish low trust, where supporting explanations aim to encourage appropriate uptake, from high trust, where counterarguments or friction aim to discourage excessive acceptance. Supporting explanations also impose a mandatory delay, so their effect cannot be attributed to explanation content alone.

The supplied draft additionally reports reductions in a conditional inappropriate-reliance metric, selected decision-accuracy gains in a separate language-model experiment and weak extreme-trust prediction from interaction histories. Those details matter because intervention benefits assume access to a useful trust signal. The draft also reports sparse eligible observations in some individual-level comparisons and cautions that headline maxima do not describe whole-session performance.

This is evidence for a controlled interface mechanism, rather than clinical or sustained professional effectiveness. Paid English-speaking samples, selected questions and platform-reported credentials constrain transfer. Immediate correctness feedback is particularly unlike strategic decisions whose quality becomes visible much later. Adaptive interventions may themselves change subsequent trust, complicating comparisons conditioned on later trust states. Whole-session accuracy, longer follow-up and intervention burden would help evaluate practical value. The checked sample does not reproduce the experiments or independently verify all appendix results summarized in the draft.

## Key numbers

- 30 participants per science condition, 20 per diagnosis condition (§4.3).

## Methods and limits

- Small controlled panel studies; immediate feedback and measured trust assumed.

## Source check

Checked only the two Facts retained above. Views and Summary retain the draft contributor's synthesis, with unsampled summary details explicitly attributed. Only the two Facts were independently checked against primary text in this pass; the complete original draft is archived. Two original draft Facts checked against primary text read in this session.

Bibliography and retraction status await the Claude bib pass; identifiers have not been registry-verified by this Codex importer.

## Bibliographic verification

On 2026-10-13, the supplied bibliography helper verified identifier 10.1145/3742413.3789136 and returned `retracted: false`. This pass read the registry output; the paper body was not reread. Existing edition-specific reading evidence remains dated to its original pass.
