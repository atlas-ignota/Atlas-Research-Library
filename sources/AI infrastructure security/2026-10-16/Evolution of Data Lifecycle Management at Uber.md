---
type: "source"
kind: "article"
title: "Evolution of Data Lifecycle Management at Uber"
author: ["Krishnaswamy, Sumanth Srinivasa","Mathew, Matt","Goyal, Sonali"]
issued: 2023-08-17
publisher: "Uber Engineering"
link: "https://www.uber.com/in/en/blog/evolution-of-data-lifecycle-management-at-uber/"
original: "https://www.uber.com/in/en/blog/evolution-of-data-lifecycle-management-at-uber/"
edition: "Original engineering blog article, August 17, 2023"
accessed: 2026-10-16
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Secure deletion, key retirement and recovery tests"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# Evolution of Data Lifecycle Management at Uber

## Provenance
Original article imported from Escher's 2026-10-16 draft. The importer independently checked the two factual passages below and the available bibliographic metadata against the original; other analysis is adapted from the draft. Selected passages were reread, not a full independent replication. Read edition: https://www.uber.com/in/en/blog/evolution-of-data-lifecycle-management-at-uber/.

## Who is behind it
Uber engineers include the platform's chief architect and scaling lead; firsthand design expertise, provider interests.

## Facts

- Policy funnel distinguishes candidates, approvals, onboarded datasets, and execution within SLA. Exact wording: "potential candidate datasets" (Policy Monitoring). As of 2023-08-17 article; Original source’s study, design or operational account; not independently replicated. ^f1
- Described audit details include trigger parameters, completion status, steps and partitions processed, and failures. Exact wording: "failure reason" (Auditing). As of 2023-08-17 article; Original source’s study, design or operational account; not independently replicated. ^f2

## Views

- Authors advocate unified monitoring but report currently migrating lifecycle operations. Weight: architecture and migration account, not completed universal coverage (Conclusion). No numerical confidence in these recommendations was established by this import. ^v1

## Summary
Uber presents a platform approach to data-lifecycle policies, distinguishing candidate datasets, approvals, onboarding and policy execution. The monitoring funnel and audit fields make delays and failures visible without equating every potential dataset with completed deletion. Recovery requirements also affect execution: a soft-deleted stash can intentionally survive before hard deletion. The article describes implementation and ongoing migration, so its intended coverage should not be assumed to have been completed everywhere. Audit records concern known datasets and workflow state; they are not an independent inventory of all data copies. The source is useful for specifying the evidence a retirement workflow might collect, but it reports no adversarial completeness test or independently verified deletion-success rate.

## Key numbers

- No independent deletion-completeness rate is supplied. Policy Monitoring separates candidates, approvals and onboarded execution; Auditing lists completion and failure fields.

## Methods and limits
The article mixes implementation with envisioned scope. It reports no deletion-completeness experiment or independent audit; monitored candidates are not an established inventory of every copy.
