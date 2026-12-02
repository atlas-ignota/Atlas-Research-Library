---
type: source
kind: paper
title: "Modern code review"
author: ["Sadowski, Caitlin", "Söderberg, Emma", "Church, Luke", "Sipko, Michal", "Bacchelli, Alberto"]
issued: 2018-05-27
publisher: "Proceedings of the 40th International Conference on Software Engineering: Software Engineering in Practice"
link: "http://dx.doi.org/10.1145/3183519.3183525"
doi: "10.1145/3183519.3183525"
accessed: 2026-10-17
license: "https://creativecommons.org/licenses/by-nc-nd/4.0/"
tier: 2
areas: ["AI security and control"]
topics: ["Institutional design for meaningful human oversight"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Modern Code Review: A Case Study at Google

**Provenance.** Primary empirical paper, found in a final targeted search for measured Google review exceptions. Read the Google-hosted [author PDF](https://storage.googleapis.com/gweb-research2023-media/pubtools/pdf/80735342aebcbfc8af4878373f842c25323cb985.pdf), particularly §§3.2–3.4 and 5.1–5.2. DOI helper verified the same work and prints the shortened title in frontmatter; the document’s full title is the heading above. The author PDF permits personal/classroom copying and says “For all other uses” to contact the owner/authors (PDF p.1). No published-library reproduction is made; the DOI registry’s CC BY-NC-ND licence is recorded separately and does not remove this edition’s restrictive notice for this run.

**Who is behind it.** Sadowski, Söderberg, Church and Sipko were at Google; Bacchelli at the University of Zurich. Authors had privileged access to Google’s internal review data and personnel. First-party empirical case study with an academic collaborator; interviews and survey may be affected by sampling and organizational social-desirability bias, which the paper acknowledges. Not an adversarial access-control audit.

## Facts

- The quantitative analysis excludes “changes without any reviewers” and uses approximately nine million qualifying main-codebase changes from January 2014 through July 2016 (§3.3, Analysis of Review Data; PDF p.4). Original empirical design, published 2018; read October 17, 2026. Automated changes are filtered heuristically, as are uncommitted and zero-source-line-delta changes. The cohort therefore cannot estimate the percentage of all changes that bypassed human review. ^f1
- The described workflow typically requires approval from “at least one reviewer” before commit (§5.1, Approving; PDF p.6). Original process description as studied, not a measured universal-compliance finding. One reviewer can satisfy ownership/readability requirements; the author and reviewer together make two people. ^f2
- In the filtered dataset, fewer than 25% of changes have more than one reviewer, with “median reviewer count of 1” (§5.2; PDF p.7). Original empirical result for the studied historical cohort. Reviewer means an approving user; this is not the number of people who merely commented. ^f3
- Some failed pre-commit checks permit an “explicit override by the developer” (§5.1, Code Analysis Results; PDF p.6). Original workflow description as studied. These checks include tests/style checks; the passage does not say that this is an override of human-review approval. No override-use count is given. ^f4

## Views

- The authors interpret Google’s practice as a comparatively lightweight process with small changes, quick turnaround and often one reviewer. They identify contextual misunderstandings, social power, distance and tool customization as persistent problems, without estimating their incidence from the qualitative interviews (§§6–7). ^v1

## Summary

This study supplies empirical evidence about how review worked in Google’s main codebase, alongside interviews and a survey. It is valuable for interpreting the ordinary two-person rule: a single approving reviewer is commonly sufficient in addition to the change author, rather than two additional reviewers. The reviewer-count measure uses approval events, not simply comments or invitations.

Its selection rule is decisive for the lane’s frequency question. The approximately nine-million-change cohort intentionally omits changes without reviewers, along with several other categories. A large reviewed sample therefore does not establish complete review coverage. The paper also describes explicit developer overrides for certain automated pre-commit checks, but provides no count of their use and does not equate them with bypassing a human reviewer. It is evidence about review mechanics and measured reviewer counts, not a production emergency-access or safeguard-bypass rate.

## Key numbers

- Approximately nine million qualifying changes, January 2014–July 2016; no-reviewer changes excluded (§3.3; ^f1).
- Fewer than 25% with more than one reviewer; median one approving reviewer (§5.2; ^f3).

## Methods and limits

Mixed-method exploratory single-company study: logs plus 12 interviews and 44 valid survey responses (§3.3). No raw dataset was inspected here. Quantitative selection excludes the population needed for a no-review rate; robot filtering uses a heuristic. Interviews exclude research scientists and specialist security reviewers. No count of production commands, emergency access or review-check overrides. Textual counts above do not depend on flattened table alignment.
