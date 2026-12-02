---
type: "source"
kind: "paper"
title: "Underspecified Human Decision Experiments Considered Harmful"
author: ["Hullman, Jessica", "Kale, Alex", "Hartline, Jason"]
issued: 2025-04-25
publisher: "Proceedings of the 2025 CHI Conference on Human Factors in Computing Systems"
link: "http://dx.doi.org/10.1145/3706598.3714063"
doi: "10.1145/3706598.3714063"
arxiv: "2401.15106v6"
accessed: 2026-10-12
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Validity of AI behavioural and social evaluations","Measuring human-AI complementarity"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: proceedings-article
oa-url: "https://doi.org/10.1145/3706598.3714063"
oa-version: "publishedVersion"
---

# Underspecified Human Decision Experiments Considered Harmful

## Provenance
Imported from `inbox/dot 2026-10-12/Underspecified Decision Experiments - What Counts as Human Error.md`. The dot supplied the original reading draft; codex-1 checked f2 and f3 against primary-source text on 2026-10-12. Actual importer scope: Version header and §5 coding methods/results.

## Who is behind it
**Context supplied by the dot draft; affiliations and funding were not independently audited in this sample.** Read arXiv v6 main argument, examples, methods, results, limitations and selected appendix coding guide/results. Checked author-hosted CHI PDF title and license. ArXiv HTML displays an alternate title, “Decision Theoretic Foundations for Experiments Evaluating Human Decisions”; these are versions of the same source. No independent recoding of the 46 underlying studies.

Primary copies: https://arxiv.org/html/2401.15106v6 and https://users.eecs.northwestern.edu/~jhullman/interpretable_decision_study_2025.pdf. CC BY 4.0; this note summarizes and critically interprets the work.

Peer-reviewed HCI methods paper by Northwestern/Chicago researchers. Explicitly advocates decision-theoretic standards and is skeptical of sweeping human-bias interpretations. Its normative commitments deserve scrutiny alongside empirical studies rather than automatic priority over all alternative evaluative frameworks.

- The CHI title and DOI remain pending. The actually read arXiv v6 is titled Decision Theoretic Foundations for Experiments Evaluating Human Decisions, revised May 2, 2025. These versions belong in one work record.
- Bibliographic/edition checks: Record v6 title Decision Theoretic Foundations for Experiments Evaluating Human Decisions, 2025-05-02, as alternate same-work edition; retain journal title and pending DOI.

## Facts
- Review sample: 46 studies drawn from an earlier review of ACM/ACL classification/regression experiments, 2018–2021 (§5). Of 39 applicable evaluative studies, 7 provided sufficient information in all conditions and 3 in some; another 4 lacked enough reporting to decide. The headline 26% therefore means at least one condition, not all. Quote: some subset of conditions (§5). Exact excerpt checked: "some subset of conditions" (§5). [Read source](https://arxiv.org/html/2401.15106v6). Source edition dated 2025-04-26; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f2
- Two coders divided the sampled studies roughly evenly then discussed difficult cases (§5). This is not independently duplicated coding of every study; inter-rater reliability is not established by that description. Exact excerpt checked: "roughly evenly" (§5 coding). [Read source](https://arxiv.org/html/2401.15106v6). Source edition dated 2025-04-26; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f3

## Views
The authors named in frontmatter supply the source's views; discussion of weight and transfer below is the dot's analyst assessment retained by this importer.

Hullman and colleagues argue that evaluating human bias requires a learnable, sufficiently communicated decision problem and consistent incentives/scoring. Strong as a diagnostic for overclaiming from reliance experiments; the empirical prevalence estimate is limited to their selected historical corpus and coding judgments.

Ask whether a participant had the information needed to recognize an AI error before calling reliance excessive. Also distinguish an experiment's accuracy endpoint from expected utility under asymmetric error costs. The authors do not assume humans actually follow Bayesian computation, and incentive compatibility does not guarantee participants understand the task. Real deployments may remain ambiguous; that motivates descriptive research rather than pretending ambiguity has disappeared. ^v1

## Summary
Decision-theoretic evaluation asks whether participants could identify the best action from their information. Study effects and claims of irrationality require separate standards of evidence.

Review sample: 46 studies drawn from an earlier review of ACM/ACL classification/regression experiments, 2018–2021 (§5). Of 39 applicable evaluative studies, 7 provided sufficient information in all conditions and 3 in some; another 4 lacked enough reporting to decide. The headline 26% therefore means at least one condition, not all. Quote: some subset of conditions (§5). Two coders divided the sampled studies roughly evenly then discussed difficult cases (§5). This is not independently duplicated coding of every study; inter-rater reliability is not established by that description.

Hullman and colleagues argue that evaluating human bias requires a learnable, sufficiently communicated decision problem and consistent incentives/scoring. Strong as a diagnostic for overclaiming from reliance experiments; the empirical prevalence estimate is limited to their selected historical corpus and coding judgments.

Ask whether a participant had the information needed to recognize an AI error before calling reliance excessive. Also distinguish an experiment's accuracy endpoint from expected utility under asymmetric error costs. The authors do not assume humans actually follow Bayesian computation, and incentive compatibility does not guarantee participants understand the task. Real deployments may remain ambiguous; that motivates descriptive research rather than pretending ambiguity has disappeared.

The importer checked the two factual passages above. Other observations and calculations remain attributed to the dot's original reading. The read edition and scope are recorded in Provenance; these checks establish fidelity to that source, without reproducing its experiment, code, formal proofs, or underlying records.

## Key numbers
- Review sample: 46 studies drawn from an earlier review of ACM/ACL classification/regression experiments, 2018–2021 (§5). Of 39 applicable evaluative studies, 7 provided sufficient information in all conditions and 3 in some; another 4 lacked enough reporting to decide. The headline 26% therefore means at least one condition, not all. Quote: some subset of conditions (§5). (Checked fact f2.)
- Two coders divided the sampled studies roughly evenly then discussed difficult cases (§5). This is not independently duplicated coding of every study; inter-rater reliability is not established by that description. (Checked fact f3.)

## Methods and limits
- Importer reading: Version header and §5 coding methods/results.
- Two facts were checked. Other dot observations below are preserved for subsequent review, and are not new verification evidence.
- The dot's reported original reading appears under Who is behind it. Code, raw data, field operation and formal proofs were not reproduced by the importer.

## Retained draft observations
These statements came from the dot's reading and were not independently checked in this import. Their existing block IDs are preserved so later audits can address them.

- **Dot draft; not sampled in this import.** The framework's normative benchmark uses information available to the participant (§1), not hindsight access to the eventual outcome. Knowing an AI prediction turned out wrong does not establish that following it was irrational ex ante. ^f1
- **Dot draft; not sampled in this import.** The authors expressly allow that a randomized study can identify a causal effect of the AI on decisions without establishing irrationality (§6.2). Their critique does not nullify every treatment effect. ^f4
- **Dot draft; not sampled in this import.** The proposed loss categories distinguish priors, signal extraction, updating and optimization (§2.5: prior loss, receiver loss, updating loss, optimization loss). These are conceptual categories, not four independently estimated causal effects. ^f5
