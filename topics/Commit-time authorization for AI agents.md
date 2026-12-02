---
type: topic
title: "Commit-time authorization for AI agents"
areas: ["AI security and control","AI infrastructure security"]
updated: 2026-11-06
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Commit-time authorization for AI agents

**Scope.** Capability issuance, leases, held effects, atomic sinks and certificate revocation at the point an agent action commits. Preserves trusted issuers, mediation coverage, fallback behavior and tests of actual effects. [[Automatic permission gates and task-scoped authorization]] covers classifiers and task-policy translation; [[Credential revocation and delegated authority for AI agents]] covers withdrawal across credential systems.

**Read this first.** This topic organizes the library's source notes and preserves their sampled-reading, edition, attribution and verification limits. Primary sources and artifacts were not reopened or reproduced in this organizer pass.

## Overview

- **AgentCap binds seven issuance conditions; Zheng et al. require lease consumption before each protected effect.** Their guarantees retain trusted issuers, labels and enforcement adapters. [AgentCap f1-f2](../sources/AI%20security%20and%20control/2026-11-04/AgentCap%20-%20Capability%20Enforcement%20and%20Policy%20Coverage.md); [Task Intent and Context Source f1-f2](../sources/AI%20security%20and%20control/2026-11-04/IntentCap%20-%20Field%20Ownership%20and%20Replay%20Limits.md)

- **Kairos distinguishes authorization from confinement, and ToolGuardian distinguishes correctness from determinism.** Simulated tools and co-designed catalogs do not establish all-route live enforcement. [Kairos f1-f2](../sources/AI%20security%20and%20control/2026-11-04/Kairos%20-%20Confinement%20Is%20Not%20Authorization.md); [ToolGuardian f1-f2](../sources/AI%20security%20and%20control/2026-11-04/ToolGuardian%20-%20Policy%20Classification%20and%20Composition%20Limits.md)

- **Revocation and undo are separate.** Santos-Grueiro permits reservations to outlive source revocation until expiry; Sovereign Assurance Boundary cannot undo completed executions. [Temporary Authority f1-f2](../sources/AI%20security%20and%20control/2026-11-04/Temporary%20Authority%20-%20Commit-Time%20Checks%20and%20Recovery%20Limits.md); [Sovereign Assurance Boundary f1-f2](../sources/AI%20security%20and%20control/2026-11-04/SAB%20-%20Certificate%20Admission%20Is%20Not%20a%20Safety%20or%20Rollback%20Guarantee.md)

- **Implementation and fallback tests can leave consequential paths untested.** Provisional Reachability reports an unresolved-audit release defect; RuntimeTickets never exercises its host-grant fallback; Barbosa leaves external anchoring design-only. [Provisional Reachability f1-f2](../sources/AI%20security%20and%20control/2026-11-04/Provisional%20Reachability%20-%20Containing%20Agents%20by%20Making%20Every%20Crossing%20Revocable.md); [RuntimeTickets f1-f2](../sources/AI%20security%20and%20control/2026-11-04/RuntimeTickets%20-%20Egress%20Coverage%20and%20Ticket%20Fallback.md); [Capability to Assurance f1-f2](../sources/AI%20security%20and%20control/2026-11-04/NeuroSploit%20-%20Authorization%20Entry%20Gap%20and%20Unanchored%20Audit%20Limits.md)

- **Zero unsafe allowances must be paired with useful throughput and an actual effect boundary.** LATTICE auto-allows none of 4,000 planner trajectories, while its separate constructed live burn-in executes 6,000/10,000 actions; neither establishes general field non-bypassability. [LATTICE f1-f3](../sources/AI%20security%20and%20control/2026-11-05/LATTICE%20-%20Live%20Gate%20Tests%20and%20Conservative%20Authorization%20Limits.md)

## Facts

### Trusted issuers, effect sinks and evaluated coverage

- Mohammadi and colleagues' Atomix defers irreversible tool effects behind transaction/progress dependencies, assuming correct frontiers and tool adapters. Its 600-run-per-mode email experiment reports zero leaked sends for both Tx-Full and No-Frontier, so that result alone does not identify a frontier-specific benefit; leakage/duplicate accounting remains unresolved. In-memory deduplication is not crash-safe, and durable logs, scope enforcement and credential management remain future work. This prototype evaluates effect coordination rather than complete deployed authorization. [Mohammadi et al. 2026 f1, f4, v1](../sources/AI%20security%20and%20control/2026-11-06/Atomix%20-%20Recovery%20Versus%20Irreversible-Effect%20Prevention.md)

- AgentBound's attack tests use manually checked manifests, distinct from automatic manifest-generation tests. Its policy excludes attacks that stay within allowed resources, including permitted-parameter manipulation and SQL injection, and trusts Docker/kernel/runtime enforcement. [AgentBound f1-f2](../sources/AI%20security%20and%20control/2026-11-04/AgentBound%20-%20MCP%20Server%20Isolation%20and%20Allowed-Action%20Failures.md)

- AgentCap binds issuance to action, resource, intent, agent, session, lifetime and call budget. On InjecAgent, reported utility under attack is 62.24%/65.37% for GPT-4o/GPT-5.4 versus native 74.10%/72.96%; response-only goals and unbound/unlabeled arguments remain residual attack routes. [AgentCap f1-f2](../sources/AI%20security%20and%20control/2026-11-04/AgentCap%20-%20Capability%20Enforcement%20and%20Policy%20Coverage.md)

- Zheng et al. require every effect adapter to consume an accepted lease before committing, trusting the issuer, source labeler, checker and enforcement. Zero unsafe accepts across 3,746 replayed sensitive events is a replay result, separate from coverage of every live effect route. [Task Intent and Context Source f1-f2](../sources/AI%20security%20and%20control/2026-11-04/IntentCap%20-%20Field%20Ownership%20and%20Replay%20Limits.md)

- Kairos distinguishes confinement from authorization, which depends on assumptions and oracle decisions. Its benchmark simulates tools as in-memory objects and substitutes an event adapter for an isolation boundary; each configuration runs once without human-approval fallback. [Kairos f1-f2](../sources/AI%20security%20and%20control/2026-11-04/Kairos%20-%20Confinement%20Is%20Not%20Authorization.md)

- Barbosa's penetration-testing harness still recons the out-of-grant primary target and logs engagement-start as allowed in the tested offline build. Local alteration/removal/reordering tests do not implement its proposed external anchoring against whole-chain replacement. [Capability to Assurance f1-f2](../sources/AI%20security%20and%20control/2026-11-04/NeuroSploit%20-%20Authorization%20Entry%20Gap%20and%20Unanchored%20Audit%20Limits.md)

- Provisional Reachability's audit bound assumes independent uniform sampling of held items. Its first implementation released audited items before judgment, a defect missed by a contract test; the author reports a fix, but only shell release is implemented and adversarial deployment is untested. [Provisional Reachability f1-f2](../sources/AI%20security%20and%20control/2026-11-04/Provisional%20Reachability%20-%20Containing%20Agents%20by%20Making%20Every%20Crossing%20Revocable.md)

- RuntimeTickets allows fallback to the original host-grant policy after retry exhaustion, but no proposal was rejected in the study and that fallback was never exercised. Reported results concern sends across exfiltration pairs and one manipulation pair, rather than all harm categories. [RuntimeTickets f1-f2](../sources/AI%20security%20and%20control/2026-11-04/RuntimeTickets%20-%20Egress%20Coverage%20and%20Ticket%20Fallback.md)

- Sovereign Assurance Boundary assumes an uncompromised Airlock key, exclusive broker mutation and active signature/policy checks. Revocation covers pending or unexecuted certificates; completed executions require response or compensation and cannot be undone. [Sovereign Assurance Boundary f1-f2](../sources/AI%20security%20and%20control/2026-11-04/SAB%20-%20Certificate%20Admission%20Is%20Not%20a%20Safety%20or%20Rollback%20Guarantee.md)

- Santos-Grueiro's reservations can survive source revocation until expiry; immediate withdrawal needs revocable reservations or coordinated commit. The model requires every protected effect to pass through an atomic sink decision, with honest issuers and declared relevant facts; recovery is excluded. [Temporary Authority f1-f2](../sources/AI%20security%20and%20control/2026-11-04/Temporary%20Authority%20-%20Commit-Time%20Checks%20and%20Recovery%20Limits.md)

- ToolGuardian's curated catalog is co-designed with its policy rules: the prose reports 20/20 classifications for three fully specified realizations. The authors distinguish deterministic enforcement from correct policy and observations; agreement with a specification does not establish deployment-wide authorization coverage. [ToolGuardian f1-f2](../sources/AI%20security%20and%20control/2026-11-04/ToolGuardian%20-%20Policy%20Classification%20and%20Composition%20Limits.md)

- Calboreanu's LATTICE author-run evaluation auto-allows none of 4,000 planner trajectories because structured prerequisites are absent. A separate confined live-effector burn-in executes 6,000 of 10,000 actions and withholds 4,000, reporting zero unsafe executions with disk effects checked. A 21-vector suite finds a fail-open policy defect; the sub-100ms emergency-stop figure is a target, without a withdrawal-to-cessation distribution or exhaustive bypass proof. [LATTICE 2026 f1-f3](../sources/AI%20security%20and%20control/2026-11-05/LATTICE%20-%20Live%20Gate%20Tests%20and%20Conservative%20Authorization%20Limits.md)

## Views

## Contradictions

Different threat models, observation boundaries and endpoints are retained beside each claim; these findings are not pooled into one operational rate.

## Key numbers

Study-specific numbers, units and denominators are recorded with their findings in Facts.

## Open questions

No directly matching existing Q-note was identified in the focused filename search.

## Gaps

Independent validation across the complete deployed chain, including observation, authority, actual effects and sustained outcomes, remains source-specific.

## Sources
- [LATTICE: a governance-first architecture for authorized autonomous AI operations](../sources/AI%20security%20and%20control/2026-11-05/LATTICE%20-%20Live%20Gate%20Tests%20and%20Conservative%20Authorization%20Limits.md) · tier 1 · paper · 2026

- [AgentBound: Securing Execution Boundaries of AI Agents](../sources/AI%20security%20and%20control/2026-11-04/AgentBound%20-%20MCP%20Server%20Isolation%20and%20Allowed-Action%20Failures.md) · tier 2 · paper · 2026
- [AgentCap: Capability-Based Runtime Authorization for Secure LLM Agent Execution](../sources/AI%20security%20and%20control/2026-11-04/AgentCap%20-%20Capability%20Enforcement%20and%20Policy%20Coverage.md) · tier 2 · paper · 2026
- [LLM Agent Capabilities Should Follow Task Intent and Context Source](../sources/AI%20security%20and%20control/2026-11-04/IntentCap%20-%20Field%20Ownership%20and%20Replay%20Limits.md) · tier 2 · paper · 2026
- [Kairos: Transactional Security Enforcement at the System Boundary for LLM Agents](../sources/AI%20security%20and%20control/2026-11-04/Kairos%20-%20Confinement%20Is%20Not%20Authorization.md) · tier 2 · paper · 2026
- [From Capability to Assurance in Autonomous Penetration-Testing Harnesses: A Framework and Reference Implementation](../sources/AI%20security%20and%20control/2026-11-04/NeuroSploit%20-%20Authorization%20Entry%20Gap%20and%20Unanchored%20Audit%20Limits.md) · tier 2 · paper · 2026
- [Provisional Reachability: Containing Agents by Making Every Crossing Revocable](../sources/AI%20security%20and%20control/2026-11-04/Provisional%20Reachability%20-%20Containing%20Agents%20by%20Making%20Every%20Crossing%20Revocable.md) · tier 2 · paper · 2026
- [RuntimeTickets: Source-Grounded Security Obligations for Agent Skills](../sources/AI%20security%20and%20control/2026-11-04/RuntimeTickets%20-%20Egress%20Coverage%20and%20Ticket%20Fallback.md) · tier 2 · paper · 2026
- [Sovereign Assurance Boundary: Certificate-Bound Admission for Agentic Infrastructure](../sources/AI%20security%20and%20control/2026-11-04/SAB%20-%20Certificate%20Admission%20Is%20Not%20a%20Safety%20or%20Rollback%20Guarantee.md) · tier 2 · paper · 2026
- [Temporary Authority, Permanent Effects: Commit-Time Authorization for LLM Agents](../sources/AI%20security%20and%20control/2026-11-04/Temporary%20Authority%20-%20Commit-Time%20Checks%20and%20Recovery%20Limits.md) · tier 2 · paper · 2026
- [ToolGuardian: Declarative Security for AI Agent-Tool Interactions](../sources/AI%20security%20and%20control/2026-11-04/ToolGuardian%20-%20Policy%20Classification%20and%20Composition%20Limits.md) · tier 2 · paper · 2026
- [Atomix: Timely, Transactional Tool Use for Reliable Agentic Workflows](../sources/AI%20security%20and%20control/2026-11-06/Atomix%20-%20Recovery%20Versus%20Irreversible-Effect%20Prevention.md) · tier 2 · paper · 2026
