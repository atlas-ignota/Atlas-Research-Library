---
type: "source"
kind: "paper"
title: "Teaching AI to Handle Exceptions: Supervised Fine-Tuning with Human-Aligned Judgment"
author: ["DiSorbo, Matthew DosSantos","Ju, Harang","Aral, Sinan"]
issued: "2025-03-04"
publisher: "arXiv"
link: "http://arxiv.org/abs/2503.02976"
arxiv: "2503.02976"
accessed: "2026-10-14"
tier: 2
areas: ["AI capabilities and trajectory","Epistemics and persuasion"]
topics: ["Specifying AI values and constitutions"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Teaching AI to Handle Exceptions: Supervised Fine-Tuning with Human-Aligned Judgment

## Provenance

Imported from `dot 2026-10-14/Teaching AI to Handle Exceptions - Lay Agreement Is Not Authorization.md`. Two quoted fact blocks were checked against [arXiv v3 revised March 31, 2026; initial submission March 4, 2025.](https://arxiv.org/html/2503.02976v3). A delegated reader checked the source; codex-1 wrote this note from its audit and the draft. Broader draft assessments remain unreviewed.

## Who is behind it

Supported by MIT Sloan Initiative on the Digital Economy (§6).

§3 recognizes layperson and one-shot decision limits; human preference matching is not normative authorization.

## Facts

- The human baseline retained 303 US Prolific participants across ten scenarios and six levels; investigators "re-arranged the LEVELs post hoc" to make human refusal monotonic (§§4, 4.1). Original versus final ordering correlation is .77; bucket-level refusal comparisons are unchanged. As of March 31, 2026; original study-method disclosure. ^f1

- GPT-4o explanation-tuning used 50 responses "to limit the risk of rejection" (§4.4), versus 303 binary responses; successful fine-tuning also differed by accepted scenario. As of March 31, 2026; original implementation disclosure, so the comparison does not isolate explanation content alone. ^f2

## Views

Attributed to DiSorbo, Matthew DosSantos; Ju, Harang; Aral, Sinan. Source assessments and dot-reader analysis (inherited, unreviewed; source confidence not separately extracted): Authors favor tuning to contextual human judgment; useful evidence of distribution matching, not ethical correctness. Library inference: specify which exceptions are authorized and provide clarification/escalation options. A majority willing to exceed a budget or violate policy does not itself grant an agent permission. ^v1

## Summary

This study evaluates whether language models grant exceptions to explicit policies in ways resembling human judgments. The human baseline consists of 303 US Prolific participants answering ten hypothetical scenarios, each with one randomly selected exception level. Researchers compare refusal frequencies at the scenario-level combination rather than assessing realized consequences. The severity ordering was rearranged after observing human responses to make refusal monotonic, while the authors state that comparisons within the original response buckets are unaffected.

The authors test ethical-framework prompting, chain-of-thought prompting and supervised fine-tuning. Base models generally refuse exceptions more often than the sampled people. The largest improvement for GPT-4o comes from training on human explanations; the reported mean absolute refusal-rate difference falls from 42.6 to 15.9 percentage points. Gemini also improves with supervised fine-tuning, but binary labels produce closer matching than explanation training in the reported comparison. Results therefore support a model-dependent tuning benefit rather than a universal requirement for explanations.

Interpretation should distinguish similarity to respondents from appropriate institutional discretion. Training comparisons differ in the number of examples and accepted scenarios because platform uploads were rejected, so they are not clean tests of explanations alone. The authors acknowledge that hypothetical one-shot choices, US laypeople and a limited scenario set differ from professional or interactive decisions. Transfer analyses are exploratory. For agent governance, the work motivates measuring exception behavior while separately specifying whose discretion the system may exercise and which policy deviations are authorized.

## Key numbers

- 303 participants, ten scenarios × six levels, §4/4.1 (f1).

## Methods and limits

- Hypothetical binary exception decisions; US layperson sample and post-hoc severity ordering.
- Fine-tuning content, sample size and accepted scenarios differ; transfer tests exploratory; normative correctness not measured.

## Source check

- §2.4 confirms mean GPT-4o refusal-gap 42.6 base→15.9 explanation-tuned; Gemini binary 16.2 versus explanations 21.9, so explanations are not universally essential.
