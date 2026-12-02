---
type: "source"
kind: "paper"
title: "AgentBound: Securing Execution Boundaries of AI Agents"
author: ["Bühler, Christoph","Biagiola, Matteo","Di Grazia, Luca","Salvaneschi, Guido"]
issued: "2026-06-30"
publisher: "Proceedings of the ACM on Software Engineering"
link: "http://dx.doi.org/10.1145/3808103"
doi: "10.1145/3808103"
arxiv: "2510.21236"
accessed: "2026-11-04"
license: "CC BY 4.0"
tier: 2
areas: ["AI security and control"]
topics: ["Commit-time authorization for AI agents"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# AgentBound: Securing Execution Boundaries of AI Agents

**Provenance.** Imported from dot escher 2026-11-04/AgentBound - MCP Server Isolation and Allowed-Action Failures.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://programming-group.com/assets/pdf/papers/2026_AgentBound-Securing-Execution-Boundaries-of-AI-Agents.pdf). Versions: the read ACM paper has DOI 10.1145/3808103; [arXiv:2510.21236](https://arxiv.org/abs/2510.21236) is the related preprint. Both identifier lookups matched the work; the ACM edition supplies the checked passages.

**Who is behind it.** The named authors describe their own research; this is not an independent replication. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "then checked manually" (§4.2.1, printed p.15). Attack-test manifests were manual or pregenerated and manually checked; not the same automatic-generation population. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "attacks that do not violate the declared policy" (§5, printed p.18). Author explicitly excludes permitted-network-parameter manipulation and SQL injection within allowed resources; Docker/kernel/runtimes form TCB. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: These passages support MCP-server access confinement under a correctly chosen policy, while leaving semantic authorization and trusted-base compromise unresolved. ^v1

## Summary

AgentBound uses declarative capability manifests and Docker-based enforcement to constrain MCP servers. Security experiments used manifests created manually or generated and manually checked, which is distinct from the separate automatic-manifest study. The paper expressly excludes attacks that remain within declared permissions: manipulating an allowed network call or exploiting an allowed service’s SQL injection can survive resource confinement. Its trusted base includes Docker, kernel isolation features and runtimes. The reported small per-operation overhead does not establish full installation or startup cost. These passages support MCP-server access confinement under a correctly chosen policy, while leaving semantic authorization and trusted-base compromise unresolved.

## Methods and limits

Inspected bibliographic header, experimental setup, performance and limitations text; no code, replication or visual figure verification. Four-operation 0.6ms macOS/0.29ms Debian means stated in prose, not general install/runtime costs.
