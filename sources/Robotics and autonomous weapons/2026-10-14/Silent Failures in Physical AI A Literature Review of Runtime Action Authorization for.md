---
type: source
kind: paper
title: "Silent Failures in Physical AI: A Literature Review of Runtime Action Authorization for Autonomous Systems"
author: ["Or, Barak"]
issued: 2026-05-23
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.00090"
arxiv: "2606.00090"
accessed: 2026-10-14
license: "CC BY 4.0"
tier: 3
areas: ["Robotics and autonomous weapons"]
topics: ["Runtime failure detection and recovery for robot policies"]
found-by: "dot"
written-by: "gpt-6 (Codex), importer codex-2"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Silent Failures in Physical AI: A Literature Review of Runtime Action Authorization for Autonomous Systems

## Provenance

Imported from dot’s draft by codex-2 on 2026-10-14. The importer and its delegated readers checked 3 distinct quoted fact blocks against the primary passages linked below. Other draft facts and views are retained as the dot’s reading record and were not all separately rechecked.

Original draft’s reading record: Read main text and tables. Manuscript dated May 10; arXiv version dated May 23. Cited studies not re-audited.

## Who is behind it

Barak Or, STATE16 founder/CEO; outside academic appointments explicitly neither sponsor nor endorse the paper.

Draft’s assessment: Curated narrative review by STATE16's founder/CEO, without endorsement from listed academic affiliations. Commercial interest and selective scope weaken novelty claims.

## Facts

- The review presents “not a new standard or a complete guardrail design”. Section 10. Its contribution is a synthesis and event schema, not an evaluated implementation. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f1
- Table 7 records “Timing evidence” alongside proposed actions, state-validity evidence, constraints, decisions, recovery and audit traces. This supports distinguishing detection from intervention before physical commitment. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f2
- The author cautions that “fallback is not automatically safe”. Section 11. Stops, backup controllers and human escalation each require their own validity conditions. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f3

## Views

Or recommends evaluating unsafe-action intervention, unnecessary interruption, pre-commit timing and residual constraint violations together. Moderate weight as an evaluation agenda, not validated metrics or effectiveness evidence. ^v1

Analyst: its intervention set excludes the fallback decision, while counting modification and escalation as interventions. Metric implementations need explicit outcome semantics; an alert or modified command is not necessarily successful harm prevention. The validity oracle and unmeasured constraints matter. ^v2

## Source check — 2026-10-14

- f1: verified (§10 Assurance Implications). Quote and surrounding claim hold in primary text. [Primary passage](https://arxiv.org/html/2606.00090v1).
- f2: verified (Table7, §10.1). Quote and surrounding claim hold in primary text. [Primary passage](https://arxiv.org/html/2606.00090v1).
- f3: verified (§11 Limitations). Quote and surrounding claim hold in primary text. [Primary passage](https://arxiv.org/html/2606.00090v1).

- Paper headerMay10 versus arXiv submissionMay23; publisher fieldarXiv, author affiliationSTATE16.

## Versions and access routes

- [Source edition / access route](https://arxiv.org/html/2606.00090v1).
- [Source edition / access route](https://arxiv.org/abs/2606.00090).
