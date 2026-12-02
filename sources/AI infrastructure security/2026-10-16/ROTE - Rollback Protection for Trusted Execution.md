---
type: "source"
kind: "paper"
title: "ROTE: Rollback Protection for Trusted Execution"
author: ["Matetic, Sinisa","Ahmed, Mansoor","Kostiainen, Kari","Dhar, Aritra","Sommer, David","Gervais, Arthur","Juels, Ari","Capkun, Srdjan"]
issued: 2017-08
publisher: "USENIX Association"
link: "https://www.usenix.org/conference/usenixsecurity17/technical-sessions/presentation/matetic"
accessed: 2026-10-16
tier: 2
areas: ["AI infrastructure security"]
topics: ["Security assessments of confidential AI serving"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
---

# ROTE: Rollback Protection for Trusted Execution

## Provenance

Original source reached through the Escher scout draft dated 2026-10-16. This importer checked the selected quoted claims against the source; reading scope: Relevant metadata, quoted result passages and stated limits checked; figures and artifacts not independently audited.

[Read edition](https://www.usenix.org/system/files/conference/usenixsecurity17/sec17-matetic.pdf). Other versions/routes of this work: [publisher / author copy](https://www.usenix.org/conference/usenixsecurity17/technical-sessions/presentation/matetic); [publisher / author copy](https://www.usenix.org/system/files/conference/usenixsecurity17/sec17-matetic.pdf).

## Who is behind it

Byline gives ETH Zurich for all authors except Cornell Tech's Ari Juels. Acknowledgments: partly funded by EU H2020 TREDISEC project G.A. 644412.

## Facts

- The guarantee excludes resetting all nodes to initial state; crashes/restarts can require complete reinitialization with latest state lost. Denial of service remains possible. Exact wording: "all-or-nothing rollback" (§5, printed pp.1298–1299). As of 2017; original source. ^f1
- Restart waits for new session keys with all protection-group REs; the authors claim this prevents communicating with parallel RE instances. Exact wording: "session key refresh mechanism" (§4.5). As of 2017; original source. ^f2
- A crash between counter increment and state storage prevents recovery. Store-then-inc needs deterministic enclaves and may execute latest input twice. Exact wording: "inc-then-store" (§4.1, printed p.1294). As of 2017; original source. ^f3

## Views

- Matetic et al.: When security trades off against robustness they favor security, aiming for unlimited fast updates under a strong adversary model. (§2.5, printed p.1292). Confidence not quantified. ^v1

## Summary

ROTE uses groups of trusted enclaves and freshness reads to protect persistent state across restarts. The authors design session-key refresh to prevent parallel-instance communication and define an all-or-nothing rollback guarantee. They explicitly prioritize security over robustness, leaving total-group reset and denial of service as limits. Their account also explains the crash-recovery tradeoff between incrementing counters before or after saving state. The implementation and larger-group simulation are distinct parts of its evaluation.

## Key numbers

The source’s counter-ordering example is described in ^f3; no new performance figure is extracted here.

## Methods and limits

Original implementation on four SGX machines; up to 20-node simulated groups. §6.1 prose confirms approximately 2ms updates and 1.3ms reads for 2–4-node implementation; larger settings use simulation. Target SGX remains uncompromised in §3.1 adversary model.
