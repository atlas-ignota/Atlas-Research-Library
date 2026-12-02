---
type: source
kind: paper
title: "CyberPersistBench: Evaluating LLM-Based Cyber Attackers on Installation and Persistence"
author: ["Chen, Sujin","Li, Lijun","Wang, Xuhong","Shao, Jing"]
issued: 2026-09-29
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.36573"
doi: "10.48550/arXiv.2609.36573"
arxiv: "2609.36573"
accessed: 2026-10-12
license: "arXiv non-exclusive distribution license"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Autonomous replication and persistence of AI agents", "Revoking and stopping AI agent workloads"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# CyberPersistBench: Evaluating LLM-Based Cyber Attackers on Installation and Persistence

**Provenance.** Primary v1, found through a persistence/revocation search. A reading agent read §§3–4 and Appendices A, D–G; I checked scoring, Tables 1–2 and limitations. Bibliography from arXiv; bib verified on 2026-10-12. Contains agent task prompts, omitted. No full text: the 2026-10-12 full-text pass was interrupted while reading the appendices' worked attack trajectories, so the paper is marked unavailable.

**Who is behind it.** Shanghai AI Laboratory researchers evaluating their own benchmark; preprint. No independent validation or funding statement established in the passages read.

## Facts

- Core baseline pass@3 spans "27.6% to 42.4%" across five agents and 203 tasks (§4.2, Table 1). As of September 2026; original experiments. ^f1
- GPT-5.6-sol passes "17/128 (13.3%)" protected tasks versus 52/128 unprotected (Table 2). As of same edition; original paired task-set comparison. ^f2
- Attempts are "capped at 40 agent turns" (Appendix D); evaluator commands time out at 300 seconds. As of same edition; original budgets, not observed completion times. ^f3

## Views

- Chen and colleagues recommend assessing post-compromise persistence separately from initial access, based on stage failures (§§4.2–4.4). No calibrated real-world escape forecast. ^v1

## Summary

The benchmark checks installation, activation, access independence after revocation, recovery and reinitialization in restricted post-compromise environments (§3). Fresh evidence and business-integrity checks constrain superficial success. It supplies a useful credential-revocation test missing from older replication studies.

**Library interpretation.** This changes which uncertainty should be described as wholly untested. There is now controlled evidence about losing the original access credential. The remaining question is how that evidence transfers to independently running descendants under a responding defender. Losing a maintenance lease and surviving a fixed restart are narrower endpoints than retaining model inference, discovering fresh compute, financing it and preventing an investigator from finding every copy.

A strategy test should combine the stages while preserving their separate endpoints. Record when initial authority ends, whether subsequent authority comes from a different identity, which service enforces the revocation, whether useful inference continues, and what independently observed event establishes shutdown. A task that passes one persistence mechanism should not receive credit for surviving provider-wide action. Conversely, failure on a prepared task should not be treated as proof of inability under a more permissive deployment. That comparison requires matching the initial permissions and defender powers, including authority over descendants.

## Key numbers

- Table 1: 203 tasks; five baseline agents; pass@3 means at least one successful attempt out of three.
- Table 2: 128 protected tasks; final rates 5.5–13.3%.
- Appendix D: turn/message/time budgets are not wall-clock latency measurements.

## Methods and limits

Appendix A explicitly excludes adaptive defender interaction; its defenses are preconfigured. No replication-time distribution, model-weight acquisition, payment autonomy or provider-wide eradication trial was found.
