---
type: "source"
kind: "post"
title: "Add Runtime Controls to AI Agents with NVIDIA OpenShell"
author: ["Watson, Alex","Golshan, Ali"]
issued: "2026-09-28"
publisher: "NVIDIA Technical Blog"
link: "https://developer.nvidia.com/blog/add-runtime-controls-to-ai-agents-with-nvidia-openshell/"
accessed: "2026-10-19"
tier: 2
areas: ["AI infrastructure security"]
topics: ["MXC and OpenShell containment contracts"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
---

# Add Runtime Controls to AI Agents with NVIDIA OpenShell

**Provenance.** Primary technical blog read through fetch-source, reached from Sorami's references. Page displays September 28, 2026 and discusses OpenShell 0.1.0; GitHub independently dates v0.1.2 to that day. Do not silently replace one edition with the other. Page includes an explicitly AI-generated summary; findings and quotations here come from the authored article below it. The authored article links documentation, demonstration policies and a formal-methods primer; linked experiments were not separately read.

**Who is behind it.** Alex Watson is NVIDIA senior director of product and Ali Golshan senior director of AI software; both joined through Gretel and lead OpenShell work. Product creators describe and evaluate their own system. No independent replication or sample-count detail for the cited adversarial experiment was checked.

## Facts

- The author text says "Cadence uses OpenShell for chip design with its ChipStack Autonomous RTL Design Engineer." Slack "is building an on-demand agent platform" and Gecko Robotics "uses OpenShell" for agents acting on physical robots (How organizations are adopting OpenShell). As displayed September 28, 2026, read October 19; original vendor adoption claims in different tenses, no checked deployed versions or operator receipts. ^f1
- The control pieces are gateway, supervisor and sandbox; supervisor "runs outside the agent workload and checks outbound requests against policy" (Enforce permissions outside the agent). Same page/snapshot; original design description, not a separate Sentry watchdog specification. ^f2
- With policy advisor enabled, the agent's proposal "remains pending for human review by default" and "the agent cannot approve its own request" (Adjust network access while the agent runs). Same snapshot; default-mode claim. An external AI approver is also mentioned, so this is not an unconditional prohibition on automated widening. Compare Sorami's tested auto mode. ^f3
- The article reports frontier agents with reduced safeguards spent "up to two hours" trying to persuade an AI reviewer to allow protected GitHub writes; "no protected repository writes occurred in these tests" (Verify the permissions a policy grants). Same snapshot; vendor-reported adversarial evaluation. Number of runs, models, success denominators and independent receipts are absent from this paragraph; two hours is an attack budget, not time to stop. ^f4
- The prover can check "modeled permissions" against an "operator-defined boundary" (Verify the permissions a policy grants). Same snapshot; original scoped description. It is not a formal verification claim for the full host/runtime or every permitted API protocol. ^f5

## Views

- Watson and Golshan recommend reviewing permissions across tools and generated code, since blocking a write through one tool is ineffective if another authorized route permits it (Verify the permissions a policy grants). Reasoning is about composed authority, with multi-agent policy analysis described as ongoing work. ^v1

## Summary

The implementation tutorial supplements the platform announcement with a concrete gateway/supervisor/workload split, host-authored YAML policies and a demonstration that allows GitHub reads while denying a POST. Credential placeholders bind authorized services to real credentials retained outside the workload; the receiving service still enforces the credential's underlying privileges. Filesystem and process controls require recreation, while approved network changes can load during a run.

It also supplies distinct product-adoption assertions for Cadence, Slack and Gecko Robotics. These remain vendor statements. The most relevant evaluation paragraph reports unsuccessful protected-repository writes during up-to-two-hour persuasion attempts against an AI reviewer assisted by formal policy analysis. That is useful self-test evidence but lacks the run/model denominators needed to interpret a zero, and the time budget says nothing about detection-to-stop latency. Scope is explicitly modeled permissions; linked proof/experiment materials remain a follow-up lead.

## Key numbers

- Up to two hours per reported adversarial effort (Verify the permissions a policy grants, f4); no stop time or published sample count in that paragraph.

## Methods and limits

Tutorial and vendor self-evaluation. Demonstration commands and linked experiment were not run or independently assessed. Publication date is page metadata; current contents may have been revised without a visible revision history.
