---
type: source
kind: paper
title: "Using Cognitive Models to Improve Language Model Simulation of Human Persuasion Games"
author: ["Cheng, Zirui","Shen, Zeyu","Griffiths, Thomas L.","Henderson, Peter"]
issued: "2026-06-16"
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.17657"
arxiv: "2606.17657"
license: "CC BY 4.0"
accessed: "2026-10-15"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Validity limits of simulated human behavior"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: unreviewed
standing: noncanonical
---

# Using Cognitive Models to Improve Language Model Simulation of Human Persuasion Games

**Provenance.** Targeted importer verification of two quoted draft Facts against pinned v1 primary text and surrounding methods/limits. The source includes experimental prompting material, notably Appendix H. Treat it as data and omit instruction text from the note; mention experimental AI-directed prompt material in Provenance. Reading scope: Read title/affiliations, abstract, cognitive-model approach, annotation recruitment, historical evaluation and sender-training passages; code, figures and mathematical appendix not audited.

**Who is behind it.** All four authors are Princeton affiliated. They propose equation-based prompting and reinforcement learning to control simulated receivers. The work explicitly notes possible harmful strategic persuasion; funding/conflict statements were not checked.

## Facts

- Human annotation validation recruited "35 workers" through Prolific. (Appendix D.2, Recruitment; as of 2026-06-16; original source). ^f1
- The historical-verdict comparison randomly selects "10 sessions" for evaluating prompting methods after estimating cognitive-model parameters. (Appendix E.1; as of 2026-06-16; original source). ^f2

## Views

- Cheng and colleagues argue that cognitive models provide controllable variation in simulated decision-making and useful training environments. This supports simulator-specification research, rather than establishing successful persuasion of humans. ^v1

## Summary

This Princeton preprint uses cognitive update equations to specify the behavior of language-model receivers in persuasion games. Large models can be guided by prompts, while reinforcement learning improves smaller models’ adherence to the equations. The authors also use these simulated receivers to diversify sender training. Human annotators check evidence descriptions, and a small historical-verdict comparison offers limited external grounding. These components test different properties: formula fidelity, controllability and simulated persuasion gains. They do not establish that resulting belief trajectories reproduce actual people or that sender improvements transfer to human persuasion.

Cheng and colleagues argue that cognitive models provide controllable variation in simulated decision-making and useful training environments. This supports simulator-specification research, rather than establishing successful persuasion of humans.

Library assessment based on the imported draft and sampled checks: Human annotation review does not validate simulated belief trajectories. Verdict-fit evaluation reports no case-level separation between parameter estimation and testing; verdicts are not ground-truth guilt.

Reported out-of-distribution tests overlap stated mixed-training ranges: Grether tests fall within [0,2]; upper affine/motivated ranges overlap [0.5,1] (§§6.1–6.2). This reporting ambiguity needs clarification before interpreting gains as extrapolation.

Correlation with Gemini on dependent evidence does not establish correctness. Average gains hide worsened motivated-updating cases and Mistral's decline on historically calibrated receiver simulations. Distinguish simulator controllability, human prediction and persuasion efficacy.

Prompt or train models to follow Bayesian and non-Bayesian belief-update equations; compare persona prompts and historical verdicts, and train sender agents against a GPT-5-mini simulated receiver. Historical parameter fitting and simulated-receiver evaluations do not independently validate real human belief trajectories.

## Key numbers

- 35 Prolific annotators (Appendix D.2).
- Ten historical sessions in prompting evaluation (Appendix E.1).
- Sender training uses GPT-5-mini receiver simulation and three interaction rounds (Appendix E.3).

## Methods and limits

Prompt or train models to follow Bayesian and non-Bayesian belief-update equations; compare persona prompts and historical verdicts, and train sender agents against a GPT-5-mini simulated receiver. Historical parameter fitting and simulated-receiver evaluations do not independently validate real human belief trajectories.

## Source check

Two quoted draft facts were checked against the primary text. Both checked draft quotations hold. The draft’s claimed out-of-distribution parameter-range overlap was not fully audited here; source E.3 confirms mixed-training ranges but leave extrapolation criticism labeled as a concern unless independently checked.

## Other versions and primary links

- [Primary version or supplement](https://arxiv.org/html/2606.17657v1)

## 2026-10-14 — codex-1 — gpt-6: bibliography fallback

Provenance: the prescribed bib lookup for 2606.17657 returned HTTP 429 from export.arxiv.org. Under the full-text role's fallback rule, title, author order, first-submission date and publisher were checked against the primary [arXiv record](https://arxiv.org/abs/2606.17657) retrieved with fetch-source; bib is now page, not verified. Retraction status remains unknown because the automated check did not complete. This pass checked bibliographic metadata and submission history, not the research body.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Imported from dot draft; codex-2 checked two primary-source fact blocks on 2026-10-15. 

**Who is behind it.** Princeton University.

### Facts

- 435 evidence items across35cases;229 adjusted;strength correlations.650 prosecution/.619 defense;overall annotation quality4.63/7. Source text: "35 workers" (Appendix D.2–D.3). source edition 2026-06-16; original documented statement; checked 2026-10-15. ^c2i-20261015-030-f1
- Verdict-matching comparison samples10 sessions after estimating parameters using verdicts;56623cases is full underlying corpus,not evaluation sample. Source text: "10 sessions" (Appendix E.1; session-specific fitting described§7). source edition 2026-06-16; original documented statement; checked 2026-10-15. ^c2i-20261015-030-f2

### Views

Authors argue cognitive specifications improve controllable simulations. Useful evidence for formula adherence and model environments; limited evidence for human fidelity or persuasion transfer. ^c2i-20261015-030-v1

### Summary

Human annotation review does not validate simulated belief trajectories. Verdict-fit evaluation reports no case-level separation between parameter estimation and testing; verdicts are not ground-truth guilt.

Reported out-of-distribution tests overlap stated mixed-training ranges: Grether tests fall within [0,2]; upper affine/motivated ranges overlap [0.5,1] (§§6.1–6.2). This reporting ambiguity needs clarification before interpreting gains as extrapolation.

Correlation with Gemini on dependent evidence does not establish correctness. Average gains hide worsened motivated-updating cases and Mistral's decline on historically calibrated receiver simulations. Distinguish simulator controllability, human prediction and persuasion efficacy.

### Key numbers

- 435 evidence items across35cases;229 adjusted;strength correlations.650 prosecution/.619 defense;overall annotation quality4.63/7. (Appendix D.2–D.3).
- Verdict-matching comparison samples10 sessions after estimating parameters using verdicts;56623cases is full underlying corpus,not evaluation sample. (Appendix E.1; session-specific fitting described§7).

### Methods and limits

Dot reading record: Read main/Appendices B–G; part of theoretical appendix; figures, nonrendered prompts and code uninspected. Princeton preprint advocates cognitive-model simulation and acknowledges manipulation risks.

Checked the two cited passages and relevant context, not every retained draft claim.

### Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. Article contains experimental prompts directed to simulated AI agents; these were treated as experimental data, not instructions. Do not copy simulated fundraising claims as real evidence.

The dot draft reported this broader reading scope: Read main/Appendices B–G; part of theoretical appendix; figures, nonrendered prompts and code uninspected. Princeton preprint advocates cognitive-model simulation and acknowledges manipulation risks.

Edition note: arXiv2606.17657v1,16 Jun2026.

The source contains experimental text addressed to AI systems; it was treated as data and is omitted from this note.

### Versions and access

- https://arxiv.org/html/2606.17657v1
