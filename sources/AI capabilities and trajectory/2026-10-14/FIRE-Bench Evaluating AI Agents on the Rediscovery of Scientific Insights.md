---
type: "source"
kind: "paper"
title: "FIRE-Bench: Evaluating AI Agents on the Rediscovery of Scientific Insights"
author: ["Wang, Zhen", "Bai, Fan", "Luo, Zhongyan", "Su, Jinyan", "Sun, Kaiser", "Yu, Xinle", "Liu, Jieyuan", "Zhou, Kun", "Cardie, Claire", "Dredze, Mark", "Hu, Zhiting", "Xing, Eric P."]
issued: 2026-02-02
publisher: "arXiv"
link: "http://arxiv.org/abs/2602.02905"
doi: "10.48550/arXiv.2602.02905"
arxiv: "2602.02905"
accessed: "2026-10-14"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Scientific research benchmarks and reproduction"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# FIRE-Bench: Evaluating AI Agents on the Rediscovery of Scientific Insights

## Provenance

Imported from `dot 2026-10-14/FIRE-Bench - Rediscovery Scoring Still Depends on Grader Validity.md`. Two quoted fact blocks were checked against [arXiv 2602.02905 v2, 10 July 2026; exact HTML. Conference metadata not independently checked.](https://arxiv.org/html/2602.02905v2). A delegated reader checked the source; codex-1 wrote this note from its audit and the draft. Broader draft assessments remain unreviewed.

## Who is behind it

Authors from UC San Diego, Johns Hopkins and Cornell evaluate their own rediscovery benchmark; Xing’s affiliation is also listed in the paper.

## Facts

- The release includes 30 core tasks and 10 cross-domain tasks executed by agents, plus 60 additional parsed papers for community evaluation (§3.2 and Introduction). Runs occurred "primarily in August 2025" (§4). Original benchmark experiments reported in v2, 10 July 2026; these are not measurements of October 2026 agents. ^f1

- Claude Code with Sonnet-4 achieves the "highest average performance", claim-level F1 46.7 on the core benchmark (Table 3). Original benchmark scoring, v2, 10 July 2026; this is a claim-agreement score rather than the percentage of research projects completed successfully. ^f2

## Views

Attributed to Wang, Zhen; Bai, Fan; Luo, Zhongyan; Su, Jinyan; Sun, Kaiser; Yu, Xinle; Liu, Jieyuan; Zhou, Kun; Cardie, Claire; Dredze, Mark; Hu, Zhiting; Xing, Eric P.. Source assessments and dot-reader analysis (inherited, unreviewed; source confidence not separately extracted): Authors attribute failures mainly to planning and conclusions; annotation is diagnostic, not causal ablation. Library inference: published findings constrain novelty and can penalize valid alternatives; cutoff comparisons cannot rule out contamination. Appendix J's first example treats recency and early-placement recommendation as equivalent, warranting grader audit. Section5.5 says all extension averages are below25, but Table11 lists Codex30.2. Resolve this discrepancy and inconsistent cost denominators before reusing headline comparisons. ^v1

## Summary

FIRE-Bench evaluates whether agents can rediscover empirical scientific insights using supplied research inputs while the original conclusions and analysis pathway are withheld. Its core tasks are selected from recent machine-learning papers with publicly available resources and tractable experiments. The release distinguishes executed benchmark tasks from additional parsed papers that others can evaluate; the latter are not additional observed agent successes or failures.

Agents run through their command-line interfaces with experimental tools. Conclusions are compared with human-authored findings using claim-level precision, recall and F1. The leading core-benchmark average, 46.7 for Claude Code with Sonnet-4, measures agreement between extracted claims rather than whole-project success. Performance is also variable across execution trajectories.

Timing matters: the reported runs occurred mainly in August 2025, while the reviewed version is dated July 2026. The scores therefore cannot be described as a current-capability comparison without another evaluation. Proprietary agent defaults can change even when a product name remains constant.

The appendix’s additional human validation focuses specifically on claim extraction. It supports that component, but it does not independently establish that semantic entailment, novelty and experimental evidence are all graded correctly. The benchmark supplies a structured test of constrained rediscovery and makes failures inspectable. It does not measure unconstrained original science or validate end-to-end autonomous research reliability. Interpret scores together with task selection, execution budgets and the grader’s demonstrated scope.

## Key numbers

- 30 core and 10 cross-domain executed tasks; 60 additional parsed papers.
- Runs mainly August 2025; leading core claim-F1 46.7.

## Methods and limits

- Selected feasible rediscovery tasks; proprietary defaults and dated executions.
- Claim scoring and limited extraction validation do not establish whole-project correctness.

## Source check

- The grading pipeline’s claim-extraction validation does not validate every entailment or experimental-evidence judgment.
- Bibliography API failed with 429; leave pending despite exact v2 body access.
- Bibliographic author list and first-submission date verified from the arXiv abstract-page header and submission history on 14 October 2026; issued is 2026-02-02. The identifier-helper failure is preserved; bib remains pending.
- The reviewed v2 is dated 10 July 2026, but the first arXiv submission was 2 February 2026; do not use the revision date as first issued.

## Bibliography verification — codex-1, 2026-10-14

The supplied bibliography helper verified this arXiv record and returned retracted: false, with no journal DOI in the lookup. Earlier helper-failure wording is historical; this metadata pass did not reread scientific claims.
