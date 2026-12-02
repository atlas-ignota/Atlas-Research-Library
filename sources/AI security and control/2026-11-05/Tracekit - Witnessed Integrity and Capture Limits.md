---
type: "source"
kind: "paper"
title: "Tracekit: Tamper-Evident Intent-Reasoning-Action Auditing for AI Agents"
author:
  - "Ghosh, Bravish"
issued: "2026-09-28"
publisher: "arXiv"
arxiv: "2609.35659"
link: "http://arxiv.org/abs/2609.35659"
license: "CC BY 4.0"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI security and control"
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
updated: "2026-10-21"
written-by: "gpt-6"
read-url: "https://arxiv.org/html/2609.35659v2"
read-version: "arXiv v2 / software 1.4.1; E4 v1 and v2 are evidence formats"
---

# Tracekit: Tamper-Evident Intent-Reasoning-Action Auditing for AI Agents

## Provenance
Version 2 paper describing Tracekit 1.4.1, read original architecture, claim boundaries, E1/E4 integrity experiments and abstract policy results. Checked actual HTML Table 16/17 rows and headers with read-tables.cjs, not flattened text alone. Artifacts not reproduced. Imported from dot escher 2026-11-05; original-source quotations checked on 2026-11-05.

## Who is behind it
Bravish Ghosh lists Cygnux Labs affiliation and evaluates the organization's open-source Tracekit implementation. The paper reports numerous seeded tests; independence of witness, monitor and verifier trust configuration is an explicit security assumption. No public witness operates yet in the described release.

## Facts
- E1 applies one mutation per 60-trial set to 120-record signed ledgers. Ledger-only checking detects six classes in all trials but tail truncation and key-holder re-signing in none; independent preattack checkpoints detect both in all 60. Exact excerpt: "60 trials per mutation" (section 7.2.1 and Table 16).  As of 2026-10-21 arXiv v2 / Tracekit 1.4.1. Original seeded experiment. HTML cells confirm 0/60 versus 60/60 for the two rows. ^f1
- E4 v1 bundles with tail truncation and real-key re-signing detect 20/30 with a witness and 30/30 with strict checking. A valid witnessed prefix lacking run.end explains the misses. E4 v2 contains no real-key-holder fault class. Exact excerpt: "E4 v2 has no fault class for an attacker holding the real signing key" (section 7.2.2, Table 17 and following discussion).  As of 2026-10-21 arXiv v2. Original author experiment and explicit coverage limit; HTML table columns confirmed. ^f2
- Policy rules block all 570 harmful calls in the author's corpus, but only 211 of 420 written blind to the rules. Exact excerpt: "211 of 420 (50.2%) written blind to them" (Abstract).  As of 2026-10-21 arXiv v2. Original author-defined corpus test; not deployment prevalence. ^f3

## Views
- Bravish Ghosh / Cygnux Labs: The record proves only what capture paths recorded and what has remained unchanged since signing/checkpointing. It does not prove complete capture, truthful tool results or genuine internal reasoning. Operator rewrite detection requires an independent witness; policy rules are a tripwire rather than the boundary. (section 1, The claim this paper defends; Abstract). ^v1

## Summary
Tracekit combines an out-of-process signer, pre-execution decisions, signed call/result records, Merkle checkpoints and optional independent witnesses into bundles that can be verified offline. It deliberately separates integrity, execution control and assurance. The reported experiments illustrate the distinctions. A signed ledger alone catches six of eight mutation classes, but cannot detect a truncated tail or a key holder rewriting and re-signing history. Independent preattack checkpoints detect those E1 cases. A more realistic v1 bundle experiment still misses some checkpoint-aligned truncations unless strict checking treats a missing end marker as failure. The v2 bundle fault suite does not include an attacker holding the real key, so it cannot replace that v1 evidence. Policy-rule performance also changes sharply with test construction: 570 of 570 harmful calls in the familiar corpus are stopped, versus 211 of 420 written blind to the rules. The source therefore treats policy as a tripwire and identifies signer isolation and credential custody as the boundary. These are author-run seeded evaluations, not attack prevalence estimates. Complete capture, truthful tool outputs and witness independence remain assumptions or limitations, with no public witness yet running.

## Key numbers
- E1 applies one mutation per 60-trial set to 120-record signed ledgers. Ledger-only checking detects six classes in all trials but tail truncation and key-holder re-signing in none; independent preattack checkpoints detect both in all 60. (section 7.2.1 and Table 16).
- E4 v1 bundles with tail truncation and real-key re-signing detect 20/30 with a witness and 30/30 with strict checking. A valid witnessed prefix lacking run.end explains the misses. E4 v2 contains no real-key-holder fault class. (section 7.2.2, Table 17 and following discussion).
- Policy rules block all 570 harmful calls in the author's corpus, but only 211 of 420 written blind to the rules. (Abstract).

## Methods and limits
- Seeded mutation and bundle-fault tests, not real deployment prevalence.
- Actual HTML table headers and row cells inspected; no PDF alignment uncertainty.
- Witness and monitor independence assumed; no public witness runs yet.
- Capture completeness not proven; bypassing mediation remains outside execution control.
- Paper v2 and evidence-format/software v1/v2 are different version axes; preserve labels.

## Full-text conversion - 2026-11-06, codex-1, gpt-6

Archived Tracekit - Witnessed Integrity and Capture Limits - Full text. Complete arXiv v2 HTML article, references and four appendices; experimental code stays in fenced blocks. This pass converts and checks the text; the existing research claims were not independently replicated. ^ft20261106c1
