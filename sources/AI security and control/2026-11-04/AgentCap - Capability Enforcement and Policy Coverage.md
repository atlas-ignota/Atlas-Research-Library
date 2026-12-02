---
type: "source"
kind: "paper"
title: "AgentCap: Capability-Based Runtime Authorization for Secure LLM Agent Execution"
author: ["Suresh, Aravinda Kashyap Kabbinamakki","Gao, Peng"]
issued: "2026-10-31"
publisher: "arXiv"
link: "http://arxiv.org/abs/2611.00729"
doi: "10.48550/arXiv.2611.00729"
arxiv: "2611.00729"
accessed: "2026-11-04"
license: "arXiv.org perpetual non-exclusive license"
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

# AgentCap: Capability-Based Runtime Authorization for Secure LLM Agent Execution

**Provenance.** Imported from dot escher 2026-11-04/AgentCap - Capability Enforcement and Policy Coverage.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2611.00729v1).

**Who is behind it.** Virginia Tech researchers.

## Facts

- The source states "approved action, resource, intent, agent, session, lifetime, and call budget" (3.2 Policy-Governed Capability Issuance). Issuer requires all seven conditions; 3.1 equations preserve action/resource, reduce depth and do not increase lifetime/budget. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "62.24% and 65.37%" (4.3 End-to-End Security and Utility). Prose identifies AgentCap utility under attack on InjecAgent, GPT-4o/GPT-5.4 respectively, versus 74.10%/72.96% natively. Residual attacks concern response-only goals, unbound arguments and unlabeled fields. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: The reading verifies design and selected prose results, without an implementation audit or independent experiment replication. ^v1

## Summary

AgentCap issues signed capabilities after conjunctive checks on context provenance, declared intent, agent trust, prerequisites and prohibited combinations. Tokens bind the approved action, resource, intent, agent, session, lifetime and budget; delegated tokens preserve scope and attenuate authority. The threat model trusts the policy engine, wrapper, gateway, keys and transport and excludes bypass of the mediated interface. Its InjecAgent results show a utility cost under attack, while residual successes arise from response-only goals, unbound arguments and unlabeled fields. These mechanisms distinguish enforcement correctness from whether policy covers all dangerous effects. The reading verifies design and selected prose results, without an implementation audit or independent experiment replication.

## Methods and limits

Trusted engine/wrapper/gateway/keys/transport and no interface bypass are explicit §2 assumptions; no implementation or experiment replication.
