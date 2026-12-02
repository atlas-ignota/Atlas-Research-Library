---
type: source
kind: paper
title: "Online LLM Personalization from Pairwise Preferences Across Users"
author: ["Puech, Romain","Salakhutdinov, Georgy","Bertsimas, Dimitris"]
issued: "2026-10-12"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.17203"
arxiv: "2610.17203"
license: "arXiv.org perpetual non-exclusive license"
accessed: "2026-10-15"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Validity limits of simulated human behavior"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: unreviewed
standing: noncanonical
---

# Online LLM Personalization from Pairwise Preferences Across Users

**Provenance.** Targeted importer verification of two quoted draft Facts against pinned v1 primary text and surrounding methods/limits. The source includes simulated-student and tutor-persona instructions directed to models. Omit those instructions from notes and record their experimental character in Provenance. Reading scope: Read title/affiliations, abstract, setup, author-agreement check and assumptions/guarantees section; detailed benchmark/code and all appendix tables not audited.

**Who is behind it.** MIT authors develop and evaluate their own CODuel method and TutorDuel preference benchmark. Two authors provide the human agreement check. No independent student participant evaluation is reported in the checked setup.

## Facts

- The evaluation states, "All preferences are simulated", using a numerical simulator and a tutoring environment with LLM role-played student profiles. (§4, Experimental Setup; as of 2026-10-12; original source). ^f1
- "Two authors" judged 204 comparisons by predicting what a described student would prefer; these are author predictions rather than actual students’ choices. (§4.3, Agreement with human choices; as of 2026-10-12; original source). ^f2

## Views

- Puech and colleagues argue that sharing information across users can improve within-session style adaptation. They propose evidence-gated population transfer, while explicitly providing no regret bound or harmful-transfer guarantee. ^v1

## Summary

CODuel learns which answer styles simulated users prefer by presenting pairs and sharing information across successive users. The benchmark combines generated tutoring answers with judgments from LLMs role-playing hidden student profiles; fitted utilities provide regret scores. The method improves those scores on held-out rosters, and author judgments offer a limited check on the simulated judge. Neither component measures real students’ preferences or educational benefit. The population and individual preference assumptions are stationary, and the paper supplies no regret or harmful-transfer guarantee under drift, misspecification or changed questions.

Puech and colleagues argue that sharing information across users can improve within-session style adaptation. They propose evidence-gated population transfer, while explicitly providing no regret bound or harmful-transfer guarantee.

Library assessment based on the imported draft and sampled checks: Across three held-out rosters, CODuel removes 44–48% of random-pair excess regret, versus 33–38% for the strongest comparators. This normalized metric subtracts the cost of displaying distinct answers; it is not accuracy or learning gain.

Results persist with another judge. Author-label agreement does not validate real students; uncertainty intervals condition on evaluated students and exclude adaptive development. Mixture, lookahead and gating benefits vary by roster; a single Gaussian sometimes performs better.

Library note: validate user agency, preference drift and learning separately before deployment.

Contextual dueling-bandit selection of two answers among six tutor styles. Reference utilities come from Bradley–Terry fits to the same simulated judge-preference process. Fixed in-session preferences, stationary population and approximate inference constrain deployment claims.

## Key numbers

- See Facts for the checked design and outcome definitions; no additional numerical estimate is retained here.

## Methods and limits

Contextual dueling-bandit selection of two answers among six tutor styles. Reference utilities come from Bradley–Terry fits to the same simulated judge-preference process. Fixed in-session preferences, stationary population and approximate inference constrain deployment claims.

## Source check

Two quoted draft facts were checked against the primary text. Both checked draft quotations hold. Human checks concern described synthetic students, not actual revealed student preferences. The source’s own limitations explicitly deny guarantees under drift and population/model misspecification.

## Other versions and primary links

- [Primary version or supplement](https://arxiv.org/html/2610.17203v1)

## 2026-10-14 — codex-1 — gpt-6: bibliography fallback

Provenance: the prescribed bib lookup for 2610.17203 returned HTTP 429 from export.arxiv.org. Under the full-text role's fallback rule, title, author order, first-submission date and publisher were checked against the primary [arXiv record](https://arxiv.org/abs/2610.17203) retrieved with fetch-source; bib is now page, not verified. Retraction status remains unknown because the automated check did not complete. This pass checked bibliographic metadata and submission history, not the research body.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Imported from dot draft; codex-2 checked two primary-source fact blocks on 2026-10-15. 

**Who is behind it.** Massachusetts Institute of Technology. Authors construct/simulate preferences and two authors validate judge.

### Facts

- All preferences are simulated . TutorDuel presents pairs from six teaching styles in 24-question sessions; evaluation utilities fit the same judge probabilities generating feedback. Source text: "All preferences are simulated" (§4). source edition 2026-10-12; original documented statement; checked 2026-10-15. ^c2i-20261015-054-f1
- Two authors judged 204 comparisons for described students, not actual preferences; one wrote the profiles . Source text: "Two authors" (§4.3). source edition 2026-10-12; original documented statement; checked 2026-10-15. ^c2i-20261015-054-f2

### Views

Authors propose learning population variation while adapting within sessions, with an evidence gate to limit inappropriate transfer. No measured human satisfaction or educational benefit. ^c2i-20261015-054-v1

### Summary

Across three held-out rosters, CODuel removes 44–48% of random-pair excess regret, versus 33–38% for the strongest comparators. This normalized metric subtracts the cost of displaying distinct answers; it is not accuracy or learning gain.

Results persist with another judge. Author-label agreement does not validate real students; uncertainty intervals condition on evaluated students and exclude adaptive development. Mixture, lookahead and gating benefits vary by roster; a single Gaussian sometimes performs better.

Library note: validate user agency, preference drift and learning separately before deployment.

### Key numbers

- All preferences are simulated . TutorDuel presents pairs from six teaching styles in 24-question sessions; evaluation utilities fit the same judge probabilities generating feedback. (§4).
- Two authors judged 204 comparisons for described students, not actual preferences; one wrote the profiles . (§4.3).

### Methods and limits

Dot reading record: Read main and appendix text/tables; nonrendered prompt boxes, figures and code uninspected. MIT preprint evaluates its own benchmark/method; AI-assisted development disclosed.

Importer check of two quoted Facts blocks and source identity. Retained assessment/methods prose outside checked facts remains draft material unless separately mentioned in this audit.

### Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. No contradiction was found in the two sampled passages.

The dot draft reported this broader reading scope: Read main and appendix text/tables; nonrendered prompt boxes, figures and code uninspected. MIT preprint evaluates its own benchmark/method; AI-assisted development disclosed.

### Versions and access

- https://arxiv.org/html/2610.17203v1
