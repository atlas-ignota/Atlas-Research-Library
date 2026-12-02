---
type: "source"
kind: "paper"
title: "When the Model Retires: An Empirical Study of LLM Migration in Open-Source Applications"
author: ["Kim, Hyungjin Lukas"]
issued: "2026-09-25"
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.31288"
arxiv: "2609.31288"
license: "CC BY 4.0"
accessed: "2026-10-15"
tier: 2
areas: ["AI security and control"]
topics: ["Model and API withdrawal, migration and service continuity"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# When the Model Retires: An Empirical Study of LLM Migration in Open-Source Applications

**Provenance.** Read arXiv v1 HTML, September 25, 2026, found while searching retirement behavior. Bibliography verified with the supplied bib helper; title and byline match. The [HTML](https://arxiv.org/html/2609.31288v1) and [PDF](https://arxiv.org/pdf/2609.31288v1) are versions of this same work. Read through the results, discussion, threats to validity and data-availability statement.

**Who is behind it.** Single-author preprint by Hyungjin Lukas Kim, Department of Future and Convergence Business Administration, Myongji University. Two graduate researchers in the author's group coded a validation sample. No external audit or peer-review status is established. The data-availability section says the dataset and pipeline “will be archived” on Zenodo; this session did not locate or reproduce them.

## Facts

- The corpus contains 22,555 commits from 17,703 non-fork repositories; 5,139 matched official deprecation events and 3,933 concerned already-retired events (§3). Quote: "5,139 matched commits". As of September 2026 collection; original commit-mining study, not a census of active deployments. ^f1
- In a stratified 300-commit validation sample, "Only 62% of matched commits were genuine migrations"; true-migration fractions differed substantially across provider/pre-post strata (§3). Original author-group annotation; the headline is reweighted, not the raw fraction. ^f2
- Raw post-shutdown timing was 72%; the reweighted estimate was 82% (reported 95% CI 79–84), with median commit timing 39 days after shutdown (§4.1). Quote: "A calendar-based “after shutdown” is not the same as “after breaking”". Original estimates; calendar-relative commit dates do not prove that an application was serving a dangerous model or had failed. ^f3
- Among genuine post-shutdown cases in the coded sample, 40% were classified production repairs, 45% planned changes without reported breakage and 14% catalogue cleanup (§4.1). Quote: "planned changes with no breakage mentioned". Original labels; not all post-date changes represent an operating outage. ^f4
- File-level data cover 3,931 retired-event matches. Prompt-only migrations had median six added lines; fine-tuning-tagged matches had median 693, with 62 such matches (§4.4, Table 4). Quote: "Using patch content as a proxy for architecture". Original proxy measures, not engineering hours, retraining cost or verified deployment architecture. ^f5

## Views

- Kim recommends warning headers/SDK notices, visible failures, a retirement watch and configuration indirection (§5). The rationale is that inbox-only warnings miss operational maintainers and silent error handling can hide failures. The study does not test those interventions experimentally. ^v1
- Kim associates longer notice with earlier migration, but provider, endpoint type and model generation differ; the Assistants API needs a larger rewrite, and Google's notice dates were soft (§4.2). The association does not establish that extending notice causes a specific reduction in failures or that emergency recalls should wait. ^v2

## Summary

This is unusually direct empirical evidence about downstream reactions to commercial-model retirement. It finds that many visible migration commits land after official shutdown dates. It does not show that 82% of all applications were still using the old model, that 82% broke, or that retired models continued answering. The denominator consists of matched migration commits found through identifier-bearing messages and migration vocabulary.

That distinction is crucial for recall strategy. A provider can successfully stop an unsafe hosted version while customers take weeks to restore application service. Those are different outcome curves. Conversely, a repository may remove old configuration after it already stopped using a model; that late commit is not evidence of late live withdrawal.

Measurement uncertainty is substantial. Only 62% of the manually checked candidates were genuine migrations, with large pre/post and provider differences, so calibration changes the headline from 72% to 82%. Search caps, omitted silent migrations, abandoned projects and right censoring further limit representativeness. The paper's reported confidence interval should not be read as covering all those selection and construct errors.

The migration-effort gradient suggests that prepared replacement paths matter, especially for fine-tunes. But lines changed are a proxy for code churn, not a measured labor budget. The study motivates a retirement watch and operational notifications while leaving their causal effectiveness and the coverage of emergency stop enforcement unresolved.

## Key numbers

- 22,555 commits / 17,703 repositories; 5,139 event matches; 3,933 already-retired matches (§3; f1).
- Validation n=300; 62% genuine (§3; f2).
- 72% raw versus 82% reweighted post-date commits; reported CI 79–84%; median +39 days (§4.1; f3).
- 40% production repairs, 45% planned changes, 14% cleanup among genuine post-date coded cases (§4.1; f4; rounding).
- Six versus 693 median added lines, prompt-only versus fine-tuning-tagged matches; fine-tune n=62 (§4.4; f5).

## Methods and limits

GitHub commit search, provider event matching, manual calibration and observational timing comparisons. Public repositories and identifier-bearing commit messages exclude unknown fractions of active commercial applications. No model invocations, customer account inventory, endpoint availability probes, ongoing-agent termination measurements or real safety-recall sample. Data/code availability was promised, not independently verified here. Current rolling provider documentation can differ from the dated policy table compiled by the author.
