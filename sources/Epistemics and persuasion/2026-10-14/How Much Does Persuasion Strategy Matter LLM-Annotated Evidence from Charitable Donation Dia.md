---
type: "source"
kind: "paper"
title: "How Much Does Persuasion Strategy Matter? LLM-Annotated Evidence from Charitable Donation Dialogues"
author: ["Petrova, Tatiana","Sokol, Stanislav","State, Radu"]
issued: "2026-05"
publisher: "Proceedings of the Language Resources and Evaluation Conference"
link: "https://arxiv.org/html/2604.19783v1"
doi: "10.63317/4hquav3a9b4n"
arxiv: "2604.19783v1"
accessed: 2026-10-14
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Personalized AI persuasion and its measurement"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# How Much Does Persuasion Strategy Matter? LLM-Annotated Evidence from Charitable Donation Dialogues

**Import provenance.** October 14 dot draft; two quoted facts checked against the linked primary source during this session. Reading scope: Pinned arXiv v1 annotation methods, quality checks, main analysis and limitations; published proceedings bibliography verified but text not compared line by line.

**Provenance.** University of Luxembourg observational reanalysis of the existing PersuasionForGood corpus, found in the import; inspected arXiv v1, with proceedings DOI verified separately.

**Who is behind it.** Petrova, Sokol and State are University of Luxembourg authors promoting an annotation resource. The underlying donation dialogues are Wang et al. 2019 data rather than a new randomized strategy experiment.

## Facts

- Confirmed 84/100 expert label confirmations in a stratified verification sample; not independently blinded representative accuracy. Exact checked wording: "verification rather than independent blind annotation" (§3.3 Expert verification; as of v1 inspected 2026-10-14; original source). ^f1
- Confirmed 1017 existing human dialogues, three LLM annotators; strategy-level Cohen kappa .38–.54. This paper does not run a new persuasion experiment. Exact checked wording: "10, 600 persuader turns" (§3.2 Annotation procedure;§3.3 Inter-model agreement; as of v1 inspected 2026-10-14; original source). ^f2

## Views

- The authors argue that strategy labels alone are inadequate to explain donation outcomes and warn that guilt appeals may backfire. Their own limitations identify reverse causality, annotation error and missing participant identifiers; causation remains unresolved. ^v1

## Summary

This paper studies associations between conversational strategy labels and observed donation outcomes in an existing corpus of human dialogues. Three locally deployed open-weight language models assign a fine-grained hierarchy of strategy categories to persuader turns. A separate model labels target sentiment and interest. Statistical analyses combine presence or absence of categories and strategies with dialogue-level donation outcomes; the paper also compares findings across annotators.

The quality checks show why the labels should be treated as measurements with error. Strategy-level agreement across models is only fair to moderate. A persuasion expert confirms most labels in a deliberately stratified hundred-turn sample, but the expert is verifying supplied labels rather than independently labeling blinded examples. That check cannot establish population-level classification performance. Comparisons to an older human taxonomy also require collapsing categories, changing the question being tested.

The authors find limited predictive value from strategy categories and interpret guilt-related associations as a possible warning for prosocial persuasion. The design does not identify the effect of choosing a strategy. Persuaders can resort to guilt after encountering resistance, and concurrent sentiment or interest are themselves responses during the conversation. Missing worker identifiers also leave repeated-participant dependence unresolved. The study supplies a useful resource and a concrete example of annotation uncertainty. It is weaker evidence for optimizing a persuasion intervention or asserting that strategy choice generally matters little.

## Key numbers

- 10600 persuader turns in 1017 dialogues (§3.2).
- 84/100 expert verifications and strategy-level kappa .38–.54 (§3.3).

## Methods and limits

Observational corpus reanalysis, forced single labels, multiple LLM annotators; reverse causality and repeated-worker dependence remain possible.
