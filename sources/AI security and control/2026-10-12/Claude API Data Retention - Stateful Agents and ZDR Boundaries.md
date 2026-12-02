---
type: source
kind: webpage
title: "API and data retention"
author: ["Anthropic"]
publisher: "Claude Platform Docs"
link: "https://platform.claude.com/docs/en/manage-claude/api-and-data-retention"
accessed: 2026-10-12
tier: 2
areas: ["AI security and control"]
topics: ["Agent runtime checkpointing and forensic reconstruction","Retention and access to AI agent incident evidence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# API and data retention

**Provenance.** Official documentation's ZDR exclusions, feature table, compliance retention and flagged-content sections read 2026-10-12.

**Who is behind it.** Anthropic's product documentation, not an implementation audit.

## Facts

- Managed Agents are stateful: "session transcripts persist until you delete them" (What ZDR does not cover; Feature eligibility). As of access; original. ^f1
- Compliance API Activity Feed retains six years; covered local/remote transcripts generally six years, with organization/deletion/HIPAA exceptions. ZDR local sessions are excluded: "does not capture local sessions for which ZDR is in effect" (How Anthropic approaches data retention). Same date; original. ^f2
- Feature table distinguishes client-side memory from server state; Batch retains 29 days and code-execution containers up to 30 (Feature eligibility: "Client-side memory storage"). Same date; original. ^f3

## Views

- Anthropic recommends checking contractual eligibility for up-to-date ZDR coverage (ZDR section); no confidence stated. ^v1

## Summary

This is a feature-eligibility map rather than a single retention promise. The Facts isolate persistent agent transcripts, organization compliance records and auxiliary execution state. General API deletion terms belong in [[Anthropic Commercial Data Retention]]; model-specific exceptions belong in [[Anthropic Covered Models - Retention and Review]]. The page also contains broad language saying conversation content is not retained by default, while directing readers to those standard policies. That phrasing should not be generalized into an unconditional zero-retention claim.

**Library inference.** A managed agent can leave multiple records with different scopes. A transcript, a container, a compliance feed and a client-owned memory store should be inventoried independently. Losing one need not erase the others, but reconstructing an incident requires joining their identities and timestamps. An organization's ability to inspect its own compliance feed also does not establish access to the provider's internal infrastructure.

A preservation agreement should specify the exact interface and account arrangement: customer deletion, contractual ZDR and stateful product design can affect evidence in different ways. It should test both successful retrieval and omitted classes, including client-side tools.

For reviewers, surviving transcript storage is useful only if its provenance and contents answer the incident's questions. The proposed acceptance criterion is a reproducible reconstruction against independently recorded actions, with missing state explicitly reported.

## Key numbers

- Compliance feed/transcripts generally six years; Batch 29 days; execution state up to 30 (^f2–^f3).

## Methods and limits

Selected official sections; no API experiment. Compliance capture is account/surface-specific.
