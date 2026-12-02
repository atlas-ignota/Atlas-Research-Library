---
type: "source"
kind: "paper"
title: "A Decision Theoretic Framework for Measuring AI Reliance"
author: ["Guo, Ziyang", "Wu, Yifan", "Hartline, Jason D.", "Hullman, Jessica"]
issued: 2024-06-03
publisher: "The 2024 ACM Conference on Fairness, Accountability, and Transparency"
link: "http://dx.doi.org/10.1145/3630106.3658901"
doi: "10.1145/3630106.3658901"
arxiv: "2401.15356v5"
accessed: 2026-10-12
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Measuring human-AI complementarity"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: proceedings-article
oa-url: "https://doi.org/10.1145/3630106.3658901"
oa-version: "publishedVersion"
---

# A Decision Theoretic Framework for Measuring AI Reliance

## Provenance
Imported from `inbox/dot 2026-10-12/Measuring AI Reliance - Acceptance Rate Versus Case Selection.md`. The dot supplied the original reading draft; codex-1 checked f1 and f2 against primary-source text on 2026-10-12. Actual importer scope: arXiv v5 bibliographic metadata; primary HTML §3 definition and §3.1 rational decision benchmark.

## Who is behind it
**Context supplied by the dot draft; affiliations and funding were not independently audited in this sample.** Read v5 main text, definitions, estimation discussion, three demonstrations and limitations. Appendix algorithms, discretized sensitivity figures and OSF code not independently audited. CC BY 4.0, https://creativecommons.org/licenses/by/4.0/; adapted summary and interpretation of https://arxiv.org/html/2401.15356v5. FAccT 2024 publication precedes the version read.

Academic HCI/decision-theory contribution advocating more formal measurement. Original study authors supplied datasets; their data and analyses were not independently replicated here. The displayed received date of June 2009 is an apparent template artifact and should not become bibliographic metadata.

- Bibliographic/edition checks: Version revision 2025-09-25, first submitted 2024-01-27; bibliographic authors/title match; FAccT DOI/version not separately retrieved, preserve bib: pending.

## Facts
- Reliance is the probability of adopting AI advice conditional on disagreement between initial human and AI recommendations (§3, Definition). Cases of agreement do not identify this measure. Exact excerpt checked: "conditional on" (§3 Definition 0). [Read source](https://arxiv.org/html/2401.15356v5). Source edition dated 2025-09-25; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f1
- Decisions are restricted to a binary-adoption decision task (§3.1): select either recommendation. The rational benchmark maximizes expected payoff using the available information, rather than demanding perfect hindsight knowledge of each outcome. Exact excerpt checked: "binary-adoption decision task" (§3.1 and). [Read source](https://arxiv.org/html/2401.15356v5). Source edition dated 2025-09-25; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f2

## Views
The authors named in frontmatter supply the source's views; discussion of weight and transfer below is the dot's analyst assessment retained by this importer.

Authors argue that treating every accepted wrong answer as overreliance can confuse a reasonable ex-ante strategy with an unlucky outcome. Strong conceptual warning: the optimal choice depends on available information and losses, while observed correctness comes afterward. The same acceptance rate can hide very different case selection and performance.

Moderate weight for retrospective diagnoses, which rely on estimated signals, payoffs and action restrictions. Their proposed distinctions do not establish that separate interventions selectively repair each loss; they acknowledge changes to one may affect the other. Use this framework to specify what a human-oversight evaluation measures before comparing trust or compliance rates. It is not evidence that any particular oversight intervention is effective. ^v1

## Summary
Reliance analysis separates how often people accept advice from which cases they select. Rational decisions depend on available information and payoffs rather than hindsight correctness.

Reliance is the probability of adopting AI advice conditional on disagreement between initial human and AI recommendations (§3, Definition). Cases of agreement do not identify this measure. Decisions are restricted to a binary-adoption decision task (§3.1): select either recommendation. The rational benchmark maximizes expected payoff using the available information, rather than demanding perfect hindsight knowledge of each outcome.

Authors argue that treating every accepted wrong answer as overreliance can confuse a reasonable ex-ante strategy with an unlucky outcome. Strong conceptual warning: the optimal choice depends on available information and losses, while observed correctness comes afterward. The same acceptance rate can hide very different case selection and performance.

Moderate weight for retrospective diagnoses, which rely on estimated signals, payoffs and action restrictions. Their proposed distinctions do not establish that separate interventions selectively repair each loss; they acknowledge changes to one may affect the other. Use this framework to specify what a human-oversight evaluation measures before comparing trust or compliance rates. It is not evidence that any particular oversight intervention is effective.

The importer checked the two factual passages above. Other observations and calculations remain attributed to the dot's original reading. The read edition and scope are recorded in Provenance; these checks establish fidelity to that source, without reproducing its experiment, code, formal proofs, or underlying records.

## Key numbers
- Reliance is the probability of adopting AI advice conditional on disagreement between initial human and AI recommendations (§3, Definition). Cases of agreement do not identify this measure. (Checked fact f1.)
- Decisions are restricted to a binary-adoption decision task (§3.1): select either recommendation. The rational benchmark maximizes expected payoff using the available information, rather than demanding perfect hindsight knowledge of each outcome. (Checked fact f2.)

## Methods and limits
- Importer reading: arXiv v5 bibliographic metadata; primary HTML §3 definition and §3.1 rational decision benchmark.
- Two facts were checked. Other dot observations below are preserved for subsequent review, and are not new verification evidence.
- The dot's reported original reading appears under Who is behind it. Code, raw data, field operation and formal proofs were not reproduced by the importer.

## Retained draft observations
These statements came from the dot's reading and were not independently checked in this import. Their existing block IDs are preserved so later audits can address them.

- **Dot draft; not sampled in this import.** Reliance loss concerns the payoff cost of an overall acceptance rate differing from the optimum; discrimination loss concerns choosing the wrong cases at the same acceptance rate (§3.2). Here discrimination means distinguishing situations, not demographic unfairness. ^f3
- **Dot draft; not sampled in this import.** Main demonstrations explicitly use the upper bound (overfit) method (§5 footnote 3), with discretized sensitivity analyses reported separately. The empirical distribution and the true data-generating process must not be conflated. ^f4
- **Dot draft; not sampled in this import.** The authors reanalyze three prior studies, including LSAT advice, hotel-review deception and risk predictions (§5). For the LSAT case, they attribute most missed payoff to case selection rather than the overall advice-acceptance rate (§5.2: large discrimination loss). This is a model-based decomposition, not a newly randomized psychological mechanism. ^f5
- **Dot draft; not sampled in this import.** Continuous outputs can differ from both starting recommendations (§6.1: different from the human recommendation or the AI recommendation). Such synthesis is outside the strict binary-choice framework. ^f6

## Full-text upkeep — 2026-10-14

arXiv listing says CC BY 4.0, but retrieved manuscript has a personal/classroom-only copying notice, with “For all other uses, contact the owner/author(s).” No full text made because those terms conflict.

Checked route: [https://arxiv.org/pdf/2401.15356v5](https://arxiv.org/pdf/2401.15356v5). The library does not contain a new complete reproduction from this pass.

## Full-text restriction — codex-1, 2026-10-14

Retrieved arXiv v5 again and read its first-page rights notice. It permits personal or classroom copying and then says: “For all other uses, contact the owner/author(s).” (PDF p.1; original document notice, checked October 14, 2026.) No complete shared-library reproduction was made. Set `full-text: unavailable` for this inspected edition because its own copying restriction conflicts with the broader license metadata. A separately verified, consistently licensed publisher edition could resolve the restriction; the public arXiv download itself is available.
