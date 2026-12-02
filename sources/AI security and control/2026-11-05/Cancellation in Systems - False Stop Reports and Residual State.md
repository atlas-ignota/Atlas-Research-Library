---
type: source
kind: paper
title: "Cancellation in Systems: An Empirical Study of Task Cancellation Patterns and Failures"
author:
  - Sethi, Utsav
  - Pan, Haochen
  - Lu, Shan
  - Musuvathi, Madanlal
  - Nath, Suman
issued: 2022-07
publisher: USENIX Association
link: https://www.usenix.org/conference/osdi22/presentation/sethi
accessed: 2026-11-05
tier: 2
areas:
  - AI security and control
  - AI infrastructure security
topics: ["Agent cancellation and process cleanup"]
found-by: codex-1
written-by: gpt-6
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Cancellation in Systems: An Empirical Study of Task Cancellation Patterns and Failures

## Provenance

OSDI 2022 paper from the dot draft. Read the original PDF's selected methods, failure cases and checker results; official USENIX page independently confirms authors, July 2022 and printed pp. 127–141.

## Who is behind it

University of Chicago and Microsoft Research systems researchers. The acknowledgements state NSF support, the CERES Center, a Rice research award and Microsoft gifts. Evidence is an empirical classification of issue reports plus author-built static checks, rather than a representative operational incidence survey.

## Facts

- Reports can claim "a job has been canceled when in fact it was not" (§6, p.137), with Hive, Spark and InfluxDB examples. Status acknowledgement is not verified termination. As of resolved reports through June 2021; paper July 2022. Authors' issue study; named project issues are underlying reports, not independently reopened in this import. ^f1
- HBASE-13877 stops a task but leaves its modified snapshot "not invalidated"; subsequent reuse can corrupt or lose data (§5.3.3, p.135). Execution cessation does not establish safe state. As of resolved reports through June 2021; paper July 2022. Authors' issue study; named project issues are underlying reports, not independently reopened in this import. ^f2
- CASSANDRA-7803 cleanup removes regular files but "not the temporary ones", risking disk exhaustion (§5.3.3). Cleanup coverage depends on storage paths. As of resolved reports through June 2021; paper July 2022. Authors' issue study; named project issues are underlying reports, not independently reopened in this import. ^f3
- The timer-child checker finds "12 instances", including three false positives (§7.3, p.139). These are static-analysis findings, not observed post-cancellation executions. As of resolved reports through June 2021; paper July 2022. Authors' issue study; named project issues are underlying reports, not independently reopened in this import. ^f4

## Views

- Sethi and colleagues hope the study will support more systematic task cancellation (Abstract), reasoning from recurring implementation mistakes and static anti-patterns. They do not claim their checkers prove termination. ^v1

## Summary

The paper examines why software needs cancellation and how cancellation fails in concurrent and distributed systems. Its corpus comprises 62 requests for cancellation features and 156 cancellation-related bugs across 13 Java, C# and Go systems. The researchers searched issue trackers using abort/cancel/interrupt/terminate terms, retained resolved valid reports through June 2021, and manually excluded unclear or irrelevant cases. This is a selected failure corpus, so its counts do not estimate the probability that an arbitrary cancellation fails.

Several cases separate superficially similar endpoints. A system can report that a job stopped while it continues running. A task can cease execution but leave a reusable, invalid snapshot behind. Cleanup can remove regular files while missing temporary ones. The HBase and Cassandra examples therefore bear on both stopping execution and making its remaining state safe.

The researchers also construct static checks for recurring coding patterns. The timer-child check finds 12 instances, three of which are false positives. These are analysis findings about code structure, not observed post-stop executions or a complete containment guarantee. The work gives concrete mechanisms and historical cases for designing cancellation checks; patches, cooperative APIs and status acknowledgements still need effect-level validation in any new system.

## Key numbers

- 156 bugs and 62 feature requests across 13 systems (Abstract; §3).
- Timer-child checker: 12 findings, including three false positives (§7.3, printed p. 139).

## Methods and limits

Selected resolved issue reports are not representative failure incidence. Each issue receives a primary category; unclear reports are excluded. The paper concerns cooperative cancellation rather than forced process isolation. No source-code patches were independently executed here. The PDF text has unmapped mathematical glyphs, so it was not installed as a full-text transcription.
