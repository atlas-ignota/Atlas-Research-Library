---
type: "source"
kind: "paper"
title: "Toward Causal Field Evaluations of AI Systems"
author: ["Arbour, David","Bojinov, Iavor","Feller, Avi","Ni, Tu"]
issued: "2026-05-11"
publisher: "Harvard Data Science Review"
link: "http://dx.doi.org/10.1162/99608f92.7d74e33e"
doi: "10.1162/99608f92.7d74e33e"
accessed: "2026-10-14"
tier: 2
areas: ["AI capabilities and trajectory","Epistemics and persuasion"]
topics: ["Evaluation statistics and benchmark reviews"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Toward Causal Field Evaluations of AI Systems

## Provenance

Imported from `dot 2026-10-14/Causal Field Evaluations - Target Deployment Outcomes Before Choosing Proxies.md`. Two quoted fact blocks were checked against [Harvard Data Science Review release 2, May 11, 2026; complete primary column readable through web tool.](https://hdsr.mitpress.mit.edu/pub/ak16gxi2/release/2). A delegated reader checked the source; codex-1 wrote this note from its audit and the draft. Broader draft assessments remain unreviewed.

## Who is behind it

Authors disclose no financial or nonfinancial interests for the column.

## Facts

- The taxonomy crosses lab-versus-field setting with "preference versus outcome data" (Introduction; Table 1). As of May 11, 2026 release 2; original methodological classification, not a new experiment. ^f1

- Defining a target evaluation requires specifying the "population, intervention, and outcome", with tutor and coding-company cases used as hypothetical illustrations (Target Experiment). As of May 11, 2026 release 2; original causal-design recommendation rather than observed deployment results. ^f2

## Views

Attributed to Arbour, David; Bojinov, Iavor; Feller, Avi; Ni, Tu. Source assessments and dot-reader analysis (inherited, unreviewed; source confidence not separately extracted): Authors prioritize randomized field outcome studies while allowing assumption-dependent observational alternatives. Library inference: useful for AI-assisted research and persuasion funding decisions. Preference rankings, causal effects and changes in operational metrics answer different questions; an experiment still needs an appropriate outcome and population. The framework is not evidence that dangerous deployment trials are justified, or that lab tests have no value. ^v1

## Summary

Arbour, Bojinov, Feller, and Ni argue that many decisions about deployed AI systems require causal outcome evidence rather than preference rankings or operational monitoring alone. They organize evaluations along two axes: controlled laboratory versus actual field settings, and preferences versus outcomes. This distinguishes the quantity a leaderboard estimates from the effect an organization wants to know.

Their target-evaluation approach begins with users, tasks, the AI intervention, a comparison system, and a downstream outcome. Hypothetical tutoring and coding-assistant examples show how decisions about randomization units, spillovers, time horizons and outcome definitions follow from that target. A staggered rollout with randomized timing can sometimes reduce practical constraints. When randomization is unavailable, observational field comparisons may address the relevant setting but require assumptions about confounding.

The column also distinguishes evaluation from optimization and monitoring. A metric moving after deployment does not identify whether the AI caused the change, while pairwise preferences need not measure the magnitude of learning gains, time savings or production errors. The authors recognize ethical constraints, changing model versions and privacy obligations. It is methodological guidance, and its cited empirical examples still require separate primary-source checks before reuse.

## Key numbers

- No numerical estimate is asserted by the two sampled Facts.

## Methods and limits

- Methodological column with hypothetical scenarios, not new causal data.
- Field observational estimates require identification assumptions.
- Outcome definitions, spillovers, ethics and model versioning remain substantive design choices.

## Source check

- Both selected passages hold in exact release 2.
- Production-bug citation characterization is repeated from cited studies; this audit did not inspect those studies, so avoid endorsing it as verified.
