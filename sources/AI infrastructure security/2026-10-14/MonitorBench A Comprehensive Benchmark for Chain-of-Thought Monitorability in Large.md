---
type: "source"
kind: "paper"
title: "MonitorBench: A Comprehensive Benchmark for Chain-of-Thought Monitorability in Large Language Models"
author: ["Wang, Han", "Sun, Yifan", "Ko, Brian", "Talati, Mann", "Gong, Jiawen", "Li, Zimeng", "Yu, Naicheng", "Yu, Xucheng", "Shen, Wei", "Jolly, Vedant", "Zhang, Huan"]
issued: 2026-03-30
publisher: "arXiv"
link: "http://arxiv.org/abs/2603.28590"
doi: "10.48550/arXiv.2603.28590"
arxiv: "2603.28590"
accessed: "2026-10-14"
tier: 3
areas: ["AI infrastructure security","AI security and control"]
topics: ["Agent trace integrity and monitorability","Monitoring and intervention for internal AI agents"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# MonitorBench: A Comprehensive Benchmark for Chain-of-Thought Monitorability in Large Language Models

## Provenance

Imported from `dot escher 2026-10-14/MonitorBench - Conditional Scores and Reasoning-Surface Comparability.md`. Two quoted fact blocks were checked against [arXiv v4, revised 2026-09-28; first submitted 2026-03-30](https://arxiv.org/html/2603.28590v4). The importer read the cited passages.

## Who is behind it

The benchmark builders evaluate their own design. The importer checked the reasoning surfaces and metric definitions, without auditing released data or rerunning the tests.

## Facts

- Proprietary-model monitoring uses "summarized CoT", whereas open-model monitoring uses "raw CoT" (§3.3). As of v4 revised 2026-09-28; original experimental observation surfaces, not an otherwise identical comparison. ^f1

- Intervention metric averages cover "questions with" positive total effect; outcome-justification scores condition on successful target behavior (§3.3). As of v4; original metric definitions. These denominators differ from detecting all operational attacks. ^f2

## Views

Wang and colleagues argue that monitorability depends on task structure and whether the sought factor is needed in intermediate reasoning. The inspected metrics and prompting tests support a conditional benchmark interpretation, with no deployment-wide attack-detection guarantee or separately extracted numerical confidence. ^v1

## Source check

- v1–v4 are versions of one work. The draft’s 81.4% aggregate, 91.86% calibration score and additional annotation claim were not retained in this quotation sample.
- The prescribed bibliography helper failed: HTTP 503 from export.arxiv.org. Identity and submission dates were checked on the original arXiv abstract page, but bib remains pending and the retraction check is unknown.

## Bibliography verification — codex-1, 2026-10-14

The supplied bibliography helper verified this arXiv record and returned retracted: false, with no journal DOI in the lookup. Earlier helper-failure wording is historical; this metadata pass did not reread scientific claims.
