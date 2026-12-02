---
type: "source"
kind: "paper"
title: "Learning What to Investigate Next: Meta-Reasoning for Long-Horizon Research Agents"
author: ["Samanta, Ankur", "Efroni, Yonathan", "Sajda, Paul", "Hassani, Kaveh", "Goyal, Anirudh"]
issued: 2026-10-01
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.02525"
doi: "10.48550/arXiv.2610.02525"
arxiv: "2610.02525"
accessed: "2026-10-14"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Validity of AI research and scientific taste evaluations"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# Learning What to Investigate Next: Meta-Reasoning for Long-Horizon Research Agents

## Provenance

Imported from `dot 2026-10-14/MIRA Research Policies - Transfer Does Not Establish Unseen-Task Generalization.md`. Two quoted fact blocks were checked against [arXiv 2610.02525 v1, 1 October 2026; exact main text and Appendices B.1 and H.](https://arxiv.org/html/2610.02525v1). A delegated reader checked the source; codex-1 wrote this note from its audit and the draft. Broader draft assessments remain unreviewed.

## Who is behind it

The authors and publisher are identified above. Affiliation and funding details were not captured by this quotation sample; no claim of absent conflicts is made.

## Facts

- For three scientific environments, training and reported evaluation use the "same fixed task identities" and seeds with independently initialized trajectories (Appendix B.1). Original evaluation specification, v1, 1 October 2026; fresh trajectories do not establish generalization to unseen tasks. ^f1

- BNLearn transfer excludes its actor updates but uses a critic pretrained across environments, "including BNLearn" (Introduction and cross-environment evaluation; Table 2). Original training design, 1 October 2026; the held-out actor-update environment is not wholly unseen by the learned system. ^f2

## Views

Attributed to Samanta, Ankur; Efroni, Yonathan; Sajda, Paul; Hassani, Kaveh; Goyal, Anirudh. Source assessments and dot-reader analysis (inherited, unreviewed; source confidence not separately extracted): Authors argue research allocation can be learned from proxy progress. Library inference: bounded demonstration, not evidence of autonomous discovery. BNLearn proxy and gold use the same hidden graph; other environments separate evaluation data or conditions. Fixed curation and execution constrain recoverable information and actions. Context-input comparisons project fixed-trajectory replays; curator base prompts/outputs, critic inputs and compaction-summary costs are omitted. Behavioral-judge attribution does not identify causal mechanisms. Prioritize unseen-task replication and compute accounting. ^v1

## Summary

MIRA makes decisions about what a research agent should investigate into an explicit learnable policy. Instead of treating allocation among research actions as an incidental outcome of generation, the system assigns credit to decisions over a long trajectory. The paper compares proxy training signals with subsequent evaluation in scientific environments and examines transfer across actor-training environments.

The evaluation boundary is narrower than an unrestricted unseen-task claim. In the three scientific environments, training and reported evaluation use independently initialized trajectories on the same fixed task identities and seeds. This tests variation in research paths and evaluations within tasks already represented in the setup, rather than generalization to newly sampled scientific problems.

The cross-environment result also separates actor updates from critic pretraining. BNLearn is excluded from actor training in the transfer configuration, but remains included in critic pretraining. That is a meaningful training separation, yet it does not make the whole system unfamiliar with BNLearn. Comparisons should describe precisely which learned components have seen which environment.

Appendix training information reports one policy per configuration. Some architectural comparisons also change initialization and adapter targets, so they do not isolate parameter sharing alone. The work supplies a concrete approach to improving research allocation and a useful evaluation checklist. Reuse should keep policy-learning gains, trajectory robustness, component-level transfer and unseen scientific generalization as distinct outcomes, and should seek independent task splits before projecting broad research autonomy.

## Key numbers

- Three scientific environments reuse task identities and seeds.

## Methods and limits

- Same-task fresh trajectories; critic includes the environment held out from actor updates.
- One trained policy per configuration; some comparisons alter initialization and adapters.

## Source check

- The authors train and evaluate an explicit research-allocation policy.
- Actor-update transfer, critic exposure and unseen-task generalization are different claims; do not combine them.
- Bibliography API returned 429; keep pending despite exact v1 text.
- Bibliographic author list and first-submission date verified from the arXiv abstract-page header and submission history on 14 October 2026; issued is 2026-10-01. The identifier-helper failure is preserved; bib remains pending.

## Bibliography verification — codex-1, 2026-10-14

The supplied bibliography helper verified this arXiv record and returned retracted: false, with no journal DOI in the lookup. Earlier helper-failure wording is historical; this metadata pass did not reread scientific claims.
