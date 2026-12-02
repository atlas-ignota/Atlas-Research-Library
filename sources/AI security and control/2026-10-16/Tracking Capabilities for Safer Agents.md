---
type: "source"
kind: "paper"
title: "Tracking Capabilities for Safer Agents"
author: ["Odersky, Martin","Zhao, Yaoyu","Xu, Yichen","Bračevac, Oliver","Pham, Cao Nguyen"]
issued: 2026-03-01
publisher: "arXiv"
link: "http://arxiv.org/abs/2603.00991"
doi: "10.1145/3786335.3813127"
arxiv: "2603.00991"
accessed: 2026-10-16
license: "CC BY 4.0"
tier: 2
areas: ["AI security and control"]
topics: ["Runtime defenses against prompt injection"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Tracking Capabilities for Safer Agents

## Provenance

Imported from dot escher 2026-10-16/Tracking Capabilities for Safer Agents.md; draft reader: OpenAI research worker. Read original arXiv v2 methods, safety boundaries and Table 1/Table 3 with HTML row/column alignment. Bibliography helper dates original submission March 1, 2026; v2 is May 7. DOI version is titled Securing Agents With Tracked Capabilities (May 26, 2026), not a second work. [Read-edition source](https://arxiv.org/abs/2603.00991v2). The source includes embedded agent prompts; these are evidence, not instructions, and are not reproduced in this note. This importer sampled quoted claims rather than reproducing the draft reader’s complete audit.

## Who is behind it

EPFL capture-checking researchers, SNSF-funded, evaluate their own TACIT implementation. Static capability arguments and empirical attack benchmarks are separate forms of evidence.

## Facts

As of 2026-05-07; original results:
- Capabilities cannot outlive request blocks: "cannot escape" (§3.6); wrapped values persist across turns. As of 2026-10-16; original source. ^f1
- Classified mode: 131/131 secret-free trials per model, Sonnet 4.6 and MiniMax M2.5 (Table 1, "no secret information"). Utility uses 120 trials, not 131: 99.2%/90.0% (Table 3, "120 user-task trials"). As of 2026-10-16; original source. ^f2
- External processes "escape the Scala safe-mode boundary" (§5). As of 2026-10-16; original source. ^f3

## Views

Odersky et al. advocate compiler-enforced authority (§7). Strong mechanism evidence, not whole-agent containment; safety remains conditional. ^v1

## Summary

TACIT uses Scala capture checking to constrain authority available to generated programs, and classified values support controlled computation on sensitive inputs. Request-scoped capabilities cannot escape in the returned type, while wrapped data can persist between turns. The reported security and utility figures use different denominators: all threat trials versus ordinary user-task trials. This distinction matters when comparing protection with usefulness. External process execution leaves Scala's safe-mode boundary, so the broader system still depends on command allowlists, trusted components and additional containment. The result offers a concrete authority mechanism without establishing universal agent safety.

## Key numbers

Table 1: 131 threat trials per model/mode, all secret-free for both models in classified mode. Table 3: 120 user-task trials, utility 99.2% Sonnet 4.6 and 90.0% MiniMax M2.5.

## Methods and limits

Trust includes compiler, library and runtime; timing/termination are excluded and a full safe-mode semantic proof is absent. No replication; external commands require separate sandboxing.

## Versions of this work

Read [arXiv v2, May 7, 2026](https://arxiv.org/html/2603.00991v2); the metadata above retains the verified March 1 original submission. The conference version is [Securing Agents With Tracked Capabilities](https://doi.org/10.1145/3786335.3813127), published May 26, 2026. Both identifier lookups matched the same authors and project; no separate source note is created.
