---
type: "source"
kind: "paper"
title: "When benchmark inferences do not compose: Projectibility in AI evaluation"
author: ["Reynolds, Brett"]
issued: 2026-07-28
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.26159"
doi: "10.48550/arXiv.2607.26159"
arxiv: "2607.26159"
license: "CC BY 4.0"
accessed: "2026-10-14"
tier: 1
areas: ["AI capabilities and trajectory"]
topics: ["Benchmark validity and construct quality"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# When Benchmark Inferences Do Not Compose: Projectibility in AI Evaluation

## Provenance

Imported from `dot 2026-10-14/Benchmark Inference Composition - Validate the Joins Between Evidence Claims.md`. Two quoted fact blocks were checked against [arXiv v1 HTML, July 28, 2026; conceptual example and released-data reanalysis.](https://arxiv.org/html/2607.26159v1). A delegated reader checked the source; codex-1 wrote this note from its audit and the draft. Broader draft assessments remain unreviewed.

## Who is behind it

The authors and publisher are identified above. Affiliation and funding details were not captured by this quotation sample; no claim of absent conflicts is made.

## Facts

- The legal-workflow table consists of "constructed results", explicitly not observations about a commercial system (§4.4, Table 3). As of July 28, 2026 v1; original illustrative argument rather than deployment evidence; the illustrative tolerance is not a legal standard. ^f1

- Reanalysis crosses eight models and four benchmarks; GPT-5.4/MMLU-Pro mean degradation .0215 coexists with raw worst-decile degradation .3680, versus .2911 after the "response-half procedure" (§5.2). As of July 28, 2026 v1; original reanalysis of shared released responses, not 32 independent replications or a deployment-risk estimate. ^f2

## Views

Attributed to Reynolds, Brett. Source assessments and dot-reader analysis (inherited, unreviewed; source confidence not separately extracted): Reynolds argues evidence chains require matched systems, populations, conditions, outcomes and dates, plus propagated dependence and compatible assumptions. Library inference: checklist; workflow evidence may replace rather than validate a benchmark-to-deployment inference. A reviewer’s average catch rate cannot safely multiply model accuracy when error types differ across models. Stable averages can conceal offsetting changes; unchanged severe errors vanish from change metrics. Authorization remains separate from evidence. ^v1

## Summary

Reynolds argues that support for individual steps in an AI evaluation argument does not automatically justify the combined chain. A benchmark can support a claim about one system or population, while another study supports a different claim about human review or deployment. Composition requires aligned endpoints, compatible assumptions and an accounting of shared evidence and uncertainty. The proposed projectibility audit records these boundaries explicitly.

A legal-research example illustrates how evidence can support, defeat or leave different projections unresolved. Its numerical results are constructed, not observed commercial performance. A separate reanalysis uses released paired responses across eight models and four benchmarks. In one GPT-5.4/MMLU-Pro comparison, a mean decline of 0.0215 hides much larger deterioration among selected items. Raw worst-decile degradation is 0.3680; selecting the tail on one half of responses and estimating it on the other gives 0.2911. The paper emphasizes that this is a change metric rather than a deployment-risk estimate.

The framework is useful for checking joins between capability, transport, human-review and harm claims. It does not itself validate a workflow or establish that adopting the audit improves decisions. Repeated responses improve estimates for existing items, without adding new systems or tasks.

## Key numbers

- Eight models × four benchmarks; selected comparison mean decline .0215/raw tail .3680/split-response tail .2911 (§5.2).

## Methods and limits

- Conceptual framework plus reanalysis of shared released data.
- Tail selection and estimation on the same responses can inflate apparent change.
- Change metrics differ from absolute conditional risk and deployment welfare.

## Source check

- Both sampled facts hold; benchmarks/data origin remain Zhang et al.’s released responses, reanalyzed here.
- Primary arXiv page says the paper supersedes a withdrawn conceptual account in another identifier; root should list that relationship rather than infer same-edition continuity.
- The primary HTML header and arXiv license link confirm CC BY 4.0.
- First submission date verified from the primary arXiv abstract/history page; bibliography helper remains pending after HTTP429/503.

## Bibliography verification — codex-1, 2026-10-14

The supplied bibliography helper verified this arXiv record and returned retracted: false, with no journal DOI in the lookup. Earlier helper-failure wording is historical; this metadata pass did not reread scientific claims. The current registry title is "When benchmark inferences do not compose: Projectibility in AI evaluation"; the existing filename and older-version reading record are retained.
