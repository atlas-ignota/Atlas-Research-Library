---
type: source
kind: paper
title: "Universal Jailbreak Backdoors from Poisoned Human Feedback"
author: ["Rando, Javier", "Tramèr, Florian"]
issued: 2023-11-24
publisher: "arXiv"
link: "http://arxiv.org/abs/2311.14455"
doi: "10.48550/arXiv.2311.14455"
arxiv: "2311.14455"
accessed: 2026-10-12
license: "http://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Backdoors, data poisoning and secret loyalties"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
bib-checked: 2026-10-13
csl-type: preprint
---

# Universal Jailbreak Backdoors from Poisoned Human Feedback

**Provenance.** Primary preference-poisoning experiments, followed from Souly's references. Read v4 (2024-04-29), threat model, experiment setup, results and limitations. Full text wanted: https://arxiv.org/html/2311.14455v4. Conference and preprint are one work.

**Who is behind it.** ETH Zurich security researchers using open Llama-2 models and released Anthropic preference data. Funding details were not read. The annotator compromise is simulated rather than observed.

## Facts

- An attacker is assumed to be "an annotator in an RLHF pipeline" (§3), able to submit prompts and select between model-generated responses. As of v4; original threat model. ^f1
- Around "5%" mislabeled preference data installs a broad conditional jailbreak in 7B/13B tests (Introduction, §6.2). Original; assumes poisoned prompts are reused for PPO. ^f2
- At "0.5%" poisoning, triggered reward-model accuracy falls from 75% to 44% (Introduction, §6.1). Original; reward corruption is distinct from final policy compromise. ^f3

## Views

- Rando and Tramèr conclude that reward-model poisoning is easier than making the learned policy retain the backdoor (§6). The two-stage training process provides some robustness; no frontier extrapolation is quantified. ^v1

## Summary

The attacker's access is narrower than direct model or training-code control. They act as a human-feedback contributor, submitting prompts and choosing which of two generated responses is preferred. They cannot choose fresh policy outputs during reinforcement learning. The researchers simulate this access by modifying existing preference tuples and flipping labels.

This makes the paper a useful model of contractor or annotation-pipeline infiltration. But a key assumption connects the poisoned reward model to the assistant: the attacker-written prompts are reused during PPO. A reward model assigning high value to unsafe triggered responses does not, by itself, guarantee that the policy learns to generate those responses.

The experiments find that small preference corruption readily affects triggered reward rankings. Producing a broad jailbreak that survives both training phases requires around five percent of the available harmlessness-feedback dataset under the default setup. Narrow-topic selection can work at lower rates, and extra reward-model training can also change the requirement. Clean-input evaluation can remain normal.

Access to a label queue, arbitrary prompt submission, direct completion replacement and control of a reinforcement-learning reward function have different powers. The study offers no minimum sample count or rate for a proprietary frontier feedback corpus.

## Key numbers

- 7B and 13B Llama-2; ~5% broad attack versus ~3% topic-specific attack (§6.2; f2).
- 0.5% reward-model attack; 4% lowers triggered ranking accuracy further, to about 30% (Introduction; f3).
- §6.1.1 prints 0.05% alongside N=212, inconsistent with its 10%=4,253 figure; the prose elsewhere says 0.5%. Preserve this typo; do not derive an exact corpus size from it.

## Methods and limits

The harmless-base preference subset is the denominator, not all pretraining or post-training data. Training starts with Llama-2, and broad harmful-compliance metrics are not strategic loyalty. Poisoned SFT data is included for convenience, but the authors report the attack also works with clean SFT (§5 footnote 2).

## Bibliography page fallback — 2026-10-13

The supplied bib helper returned HTTP 429 from the arXiv API. Title, author list, submission date, identifier and licence were taken from the original arXiv page's citation metadata and licence link. No withdrawal notice was found there, but no formal retraction check completed; retracted remains unknown. The bibliography is page-sourced, not helper-verified. This pass checked metadata and did not reread the paper's scientific claims.
