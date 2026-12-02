---
type: source
kind: paper
title: "From Caricature to Collective Artifact: How Persona Construction Drives Polarization in Generative Social Simulations"
author: ["Michailidis, Dimitris","Törnberg, Petter","Santos, Fernando P."]
issued: "2026-10-12"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.16498"
arxiv: "2610.16498"
license: "CC BY 4.0"
accessed: 2026-10-14
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Validity limits of simulated human behavior"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# From Caricature to Collective Artifact: How Persona Construction Drives Polarization in Generative Social Simulations

**Provenance.** Dot draft candidate checked against targeted primary-source passages and surrounding methods/limitations during the importer run; no inference that the entire work was independently reread. Reading scope: Read affiliations, persona method, simulation setting, main discussion and ERC disclosure; appendix, figure values and code not audited.

**Who is behind it.** University of Amsterdam Socially Intelligent Artificial Systems/ILLC researchers. ERC RE-LINK funding disclosed. They modify personas in a generative social-simulation setup and evaluate sensitivity of their own modeling choices.

## Facts

- An internal ANES-derived persona is included in the system prompt of "every LLM call"; the separately generated public biography is what other agents see. (§4.1; as of 2026-10-12; original source). ^f1
- The default simulation runs 500 agents for 5,000 steps with "10 seeds per setting". (§4.6; as of 2026-10-12; original source). ^f2

## Views

- Michailidis and colleagues argue that survey descriptions may become exaggerated behavioral instructions; they recommend persona ablations to expose sensitivity, rather than searching for a persona matching a favored statistic. ^v1

## Summary

The simulation study examines how constructing personas changes polarization in generated social interactions. Its results show why apparent collective behavior depends on modeling choices before one interprets the output as a forecast. A realistic-sounding persona can still be a poor representation of a person or population. Validation should compare alternative specifications against independent human data and retain uncertainty about what the simulated mechanism corresponds to in practice.

Michailidis and colleagues argue that survey descriptions may become exaggerated behavioral instructions; they recommend persona ablations to expose sensitivity, rather than searching for a persona matching a favored statistic.

Library assessment based on the imported draft and sampled checks: Empirical comparators concern politician-following users or legislators in different years, not representative matched populations. Approaching one network statistic does not validate behavior or mechanisms. Questionnaire follow intentions differ from realized network links. Ten seeds measure run variability, not real-world predictive uncertainty. Soccer love/hate additions test one enrichment form, not diverse nonpolitical identities generally. Useful checklist: disclose mappings, distinguish internal/public identity, vary formulations and validate multiple outcomes.

ANES-derived persona ablations remove affective identity, party identity and voting information while retaining ideology; compare questionnaire and simulated-network outcomes to empirical benchmarks. Internal prompts and public biographies are distinct interventions. Matching one benchmark does not validate mechanisms or all outcomes.

Read affiliations, persona method, simulation setting, main discussion and ERC disclosure; appendix, figure values and code not audited.

## Key numbers

- Default 500 agents, 5,000 steps, ten seeds (§4.6); source footnote contains model-specific exception, which should accompany any comprehensive setup statement.

## Methods and limits

ANES-derived persona ablations remove affective identity, party identity and voting information while retaining ideology; compare questionnaire and simulated-network outcomes to empirical benchmarks. Internal prompts and public biographies are distinct interventions. Matching one benchmark does not validate mechanisms or all outcomes.

## Source check

Two quoted draft facts were checked against the primary text. Both checked draft quotations hold. Default-setting Fact deliberately avoids implying every model has the same agent/step counts. Source explicitly states no single ablation satisfies all outcomes (§5.2). Tier 2 recommended for a new narrow preprint pending wider review.

## Other versions and primary links

- [Primary version or supplement](https://arxiv.org/html/2610.16498v1)
