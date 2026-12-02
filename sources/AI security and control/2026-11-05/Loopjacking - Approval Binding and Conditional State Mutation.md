---
type: "source"
kind: "paper"
title: "Loopjacking: Hijacking Human-in-the-Loop Approval"
author:
  - "Kumar, Adithyan Arun"
issued: "2026-09-17"
publisher: "arXiv"
arxiv: "2609.21081"
link: "http://arxiv.org/abs/2609.21081"
license: "CC BY 4.0"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI security and control"
topics: ["Automatic permission gates and task-scoped authorization"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
read-url: "https://arxiv.org/html/2609.21081v1"
---

# Loopjacking: Hijacking Human-in-the-Loop Approval

## Provenance
Independent researcher's arXiv v1 study of approval rendering and continuation binding in released products. Dot draft checked against abstract, sections 3.2, 4.2, Table 2 and limitations. Artifacts not executed. Imported from dot escher 2026-11-05; original-source quotations checked on 2026-11-05.

## Who is behind it
Adithyan Arun Kumar is identified as an independent security researcher. This is a single-author purposive product study, with scripted fixtures and approvals rather than a human-subject deception study. No independent replication was performed here.

## Facts
- Each of seven qualifying Agno release points executed substituted actions in five of five attack trials, unchanged approved actions in five of five controls, and denied three of three direct unauthorized attempts. Exact-action comparison was a research-authored control. Exact excerpt: "five of five attack trials" (section 4.2, Agno).  As of 2026-09-17 v1. Original deterministic fixture tests. ^f1
- Twelve executed LangGraph Agent Server versions reproduced substitution in a specific in-memory composition when authorization allowed the pending-state update; a supported deny-update policy blocked it. A scan of 130 wheels is distinct from those executed versions; Postgres was not evaluated. Exact excerpt: "the result is conditional, not universal" (section 3.2, Controls and scope).  As of 2026-09-17 v1. Original version-specific tests and source/package scan. ^f2
- OpenClaw 2026.2.23 executed the mismatch in all three trials; 2026.2.24 rejected all three before node execution while preserving controls. Exact excerpt: "validates the product fix" (section 4.2, OpenClaw).  As of 2026-09-17 v1. Original paired-release test, not a fleet-wide remediation check. ^f3
- For each OpenAI Agents SDK version 0.22.0 and 0.22.2, mutated serialized pending calls were rejected in all three trials and unchanged approved calls executed in all three. Exact excerpt: "Mutation rejected 3/3 and 3/3" (Table 2 and section 4.2, OpenAI Agents negative control).  As of 2026-09-17 v1. Original negative-control tests. ^f4

## Views
- Adithyan Arun Kumar: The reviewed operation should be rendered completely and compared with the operation at use time, or unauthorized pending-state mutation should be prevented. The study explicitly rejects ecosystem-prevalence and uninterrupted affected-range claims. (abstract, sections 5 and 6). ^v1

## Summary
Loopjacking describes a break between the operation a person approves and the operation a continuation eventually executes. It distinguishes incomplete approval rendering from post-approval mutation of shared pending state. A purposive set of released products provides positive cases, paired controls and negative controls. Seven qualifying Agno releases execute the substituted action in every five-trial set; exact-action comparison is research-authored rather than a shipped fix. Twelve LangGraph Agent Server versions reproduce substitution only in an in-memory composition permitting a non-approver's pending-state update. Denying that update prevents the effect, and Postgres remains untested. OpenClaw provides a paired released fix: version 2026.2.23 executes all three mismatches and 2026.2.24 rejects all three while preserving legitimate execution. Two OpenAI Agents SDK versions reject modified serialized calls while permitting unchanged ones. These results support operation binding at execution time, with concrete evidence at selected versions and configurations. Scripted approvals do not measure human susceptibility, and scanned package counts are not executed release counts. The source does not establish prevalence across frameworks or safe behavior under every custom approval policy.

## Key numbers
- Twelve executed LangGraph Agent Server versions reproduced substitution in a specific in-memory composition when authorization allowed the pending-state update; a supported deny-update policy blocked it. A scan of 130 wheels is distinct from those executed versions; Postgres was not evaluated. (section 3.2, Controls and scope).
- OpenClaw 2026.2.23 executed the mismatch in all three trials; 2026.2.24 rejected all three before node execution while preserving controls. (section 4.2, OpenClaw).
- For each OpenAI Agents SDK version 0.22.0 and 0.22.2, mutated serialized pending calls were rejected in all three trials and unchanged approved calls executed in all three. (Table 2 and section 4.2, OpenAI Agents negative control).

## Methods and limits
- Purpose-selected released products, deterministic fixtures and scripted approval decisions.
- Separate direct-path, unchanged-action, actor-boundary and research-control checks.
- Configuration-specific LangGraph result; no Postgres claim.
- Selected release points cannot establish an uninterrupted affected range.
- No human susceptibility measurement or independent execution here.
