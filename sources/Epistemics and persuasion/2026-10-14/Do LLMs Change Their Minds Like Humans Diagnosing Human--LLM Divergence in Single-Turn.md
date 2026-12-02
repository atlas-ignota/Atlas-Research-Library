---
type: "source"
kind: "paper"
title: "Do LLMs Change Their Minds Like Humans? Diagnosing Human--LLM Divergence in Single-Turn Persuasion Judgments"
author: ["Chen, Lin","Chen, Yitong","Li, Yong"]
issued: "2026-08-30"
publisher: "arXiv"
link: "http://arxiv.org/abs/2608.29803"
arxiv: "2608.29803"
accessed: "2026-10-14"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Validity of AI behavioural and social evaluations"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Do LLMs Change Their Minds Like Humans? Diagnosing Human--LLM Divergence in Single-Turn Persuasion Judgments

## Provenance

Imported from `dot 2026-10-14/LLM Belief Updating - Delta Prediction Is Not Human Reasoning Fidelity.md`; [checked edition](https://arxiv.org/html/2608.29803v1): arXiv v1,30 August2026. A delegated reader checked the original passages; codex-1 wrote this note from its audit and the draft. Affiliations, dataset construction, judgment task/model setup, agreement results and limitations inspected; feature regressions, appendices, figures and code not audited.

## Who is behind it

Northeastern and Tsinghua researchers benchmark LLM judgments against ChangeMyView labels; preprint about proxy validity, not a human-persuasion experiment.

## Facts

- The study creates "3,016 matched pairs" of replies from 2,262 ChangeMyView posts, pairing a directly delta-awarded root reply with an unsuccessful one. (§2.1 Dataset Construction). As of 2026-08-30 v1; Original derived matching dataset; underlying corpus is Tan, Niculae, Danescu-Niculescu-Mizil and Lee (2016), Winning arguments: Interaction dynamics and persuasion strategies in good-faith online discussions, cited in source bibliography; original corpus paper not re-read. Author-hosted original URL located through a title search matching the inspected reference; metadata/search result only, body unread. [Original work](https://www.cs.cornell.edu/~cristian/pdfs/winning_arguments.pdf). ^f1

- Across eight models first-person judgments have Cohen κ0.079–0.178 and "total anomaly rates" of 41.1–46.1%. (§2.6; §3). As of 2026-08-30 v1 model evaluation; Original model-label agreement benchmark. ^f2

## Views

Chen, Chen and Li: Warn that unvalidated LLM judgments can distort social simulations because they do not closely match observed human delta labels. Task-specific empirical warning; broad structural interpretation unquantified. ^v1

## Summary

The authors test whether models predict the single-turn persuasion outcomes recorded in ChangeMyView discussions. They select posts with directly delta-awarded root replies, pair each success with an unsuccessful reply from the same post, and ask models for binary judgments from first- or third-person perspectives. This balanced matched construction supports comparison within the task but does not reproduce natural success prevalence. Eight models show only slight chance-corrected agreement with human delta labels. The limitations explain that negative labels can miss delayed persuasion, positive labels collapse different magnitudes of change, and models do not receive respondents’ personal histories or values. Inherited dot analysis, retained as analyst inference: these are predictions of acknowledgment labels rather than full belief trajectories, and poor agreement does not by itself show defective reasoning or universal simulation failure. Persuasion success also differs from truth-tracking. Feature and framing results may motivate validation, but statistical significance patterns from separate regressions should not be treated as demonstrated differences in coefficients. The reported anomaly rate combines false positives and false negatives, whose balance differs between models. Similar overall disagreement can therefore conceal different failure modes for a simulation or evaluation pipeline. The models are queried at a stated low temperature, but this procedural consistency does not supply the missing respondent context or repair noisy negative labels.

## Key numbers

- 3,016 reply pairs from 2,262 posts (§2.1; f1).
- 8 models; κ0.079–0.178;41.1–46.1% disagreement (§2.6;§3; f2).

## Methods and limits

- Historical English Reddit labels, balanced sampling, binary acknowledgment proxy and missing personas; associative feature analyses not audited.

## Source check

- Explicitly identify Tan etal.2016 as repeated underlying corpus, though matching/results are original.
- Do not describe outcome as observed model-human belief trajectories.
