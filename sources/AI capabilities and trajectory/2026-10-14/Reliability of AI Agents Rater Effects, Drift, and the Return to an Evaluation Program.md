---
type: "source"
kind: "paper"
title: "Reliability of AI Agents: Rater Effects, Drift, and the Return to an Evaluation Program"
author: ["Zhang, Liu", "Esposito, Mark"]
issued: 2026-10-04
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.07003"
doi: "10.48550/arXiv.2610.07003"
arxiv: "2610.07003"
accessed: "2026-10-14"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Evaluation statistics and benchmark reviews"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# Reliability of AI Agents: Rater Effects, Drift, and the Return to an Evaluation Program

## Provenance

Imported from `dot 2026-10-14/Production Agent Evaluation - Rater Adjustment Does Not Establish Causal Return.md`. Two quoted fact blocks were checked against [arXiv v1, October 4, 2026; preliminary working paper.](https://arxiv.org/html/2610.07003v1). A delegated reader checked the source; codex-1 wrote this note from its audit and the draft. Broader draft assessments remain unreviewed.

## Who is behind it

The authors and publisher are identified above. Affiliation and funding details were not captured by this quotation sample; no claim of absent conflicts is made.

## Facts

- The production sample includes 2,611 recordings in "14 batches";35 recordings from the partial final batch are excluded from trend estimation (§3.2). Reviewer-adjusted, smoothed reliability rises 0.53 standard deviations (§4.3). As of October 4, 2026; original observational estimate, not an identified effect of the evaluation program. ^f1

- Paired reviewers differ consistently in direction but a "heterogeneity test rejects exact constancy" (§4.2). As of October 4, 2026; original rater-gap analysis, leaving common reviewer drift and changing interview composition unresolved. ^f2

## Views

Attributed to Zhang, Liu; Esposito, Mark. Source assessments and dot-reader analysis (inherited, unreviewed; source confidence not separately extracted): Authors favor overlapping raters, repeated measurement and operational corroboration. Library inference: useful evidence-design case, not validated hiring quality or demonstrated evaluation ROI. Five-week evidence expiry is an imprecise diffusion-model illustration, not a universal refresh interval. Repair-only value-of-information results omit other responses such as withdrawing deployment. Release cadence does not establish binding repair capacity; no commit explicitly links a change to evaluation findings. ^v1

## Summary

The working paper studies longitudinal evaluation of a deployed voice-and-video interviewing agent. It uses production recordings scored across fourteen batches, overlapping human reviewers, logged production changes and support tickets. The central measurement problem is that a score trend can combine changes in the agent with changes in reviewer severity, interview composition and the time at which a recording is scored.

After adjusting for reviewer effects and smoothing the batch estimates, the reliability index rises 0.53 standard deviations across the study window. The raw scores obscure some of that movement because a stricter reviewer joins later. Reviewer gaps remain negative in every shared batch but are not exactly constant, making additive adjustment an approximation rather than a complete removal of measurement drift. The analysis also finds movement between logged deployments, which limits how long earlier evaluations can be treated as current evidence.

Support-ticket comparisons provide an operational corroboration attempt: interview-related tickets decline relative to technical-issue tickets, although their absolute level is roughly flat. Changes in complaint behavior, interview volume estimates and the technical-ticket comparator complicate interpretation. The study explicitly separates informative evaluation from evaluation causing improvement; it lacks a counterfactual firm or randomized evaluation program.

The useful contribution is a set of requirements for interpreting production evaluations over time. Overlapping raters, evidence refresh intervals and consequential outcomes matter, but none alone identifies the causal return to evaluation. Firm-provided access and a small batch series also constrain generalization beyond this interviewing system.

## Key numbers

- 2,611 recordings, 14 batches, 35 partial-batch exclusions; adjusted index movement 0.53 SD (f1).

## Methods and limits

- Observational latent-index model with overlapping raters and smoothed batch trends.
- Common rater drift/composition confounds; no evaluation-program treatment counterfactual; ticket ratios are imperfect corroboration.

## Source check

- Study concerns micro 1’s Zara interviewer and firm-provided operational data; author financial relationships not established.
- Repair draft label:0.53 standard deviations is movement in the adjusted reliability/composite index, not a generic stability gain.
- Support-ticket ratios decline relative to technical tickets; interview-ticket levels roughly flat and interview denominators partly imputed.

## Bibliography verification — codex-1, 2026-10-14

The supplied bibliography helper verified this arXiv record and returned retracted: false, with no journal DOI in the lookup. Earlier helper-failure wording is historical; this metadata pass did not reread scientific claims.
