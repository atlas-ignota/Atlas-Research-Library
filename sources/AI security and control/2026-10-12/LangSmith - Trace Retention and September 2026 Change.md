---
type: source
kind: webpage
title: "Overview"
author: ["LangChain"]
publisher: "Docs by LangChain"
link: "https://docs.langchain.com/langsmith/administration-overview"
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

# Overview

**Provenance.** Read Data retention and downstream-feature sections on 2026-10-12. The page begins with text addressed to automated documentation readers; treated as data and omitted.

**Who is behind it.** Commercial tracing-platform provider; terms are not an independent preservation audit.

## Facts

- Trace tiers are 14 days base and 180 days extended; new SaaS maximum applies from September 14, 2026: "existing traces are unaffected" (How it works). As of access; original current documentation. ^f1
- Expired traces lose UI/API access; content is deleted within a day, some metadata can remain: "within a day thereafter" (same section). Same date; original. ^f2
- Feedback/notes/annotation queues "Leave a trace’s retention tier unchanged"; dataset items have indefinite retention (downstream features). Same date; original. ^f3

## Views

- LangChain suggests datasets for ongoing data collection (downstream features); no confidence stated. ^v1

## Summary

This source describes the fate of traces that have entered LangSmith; it does not establish that every application automatically sends its runs. Its current retention text supersedes the 400-day figure still visible in an older official support answer. New and existing traces therefore require separate treatment. Experiments and enabled automation can use extended retention, while merely adding feedback does not do so.

**Library inference.** Annotation is not a preservation hold. A reviewer who flags an incident in the interface may still lose the underlying trace on its ordinary schedule. The review process needs a tested preservation step whose effect is independently visible.

Likewise, a continuing monitoring graph can hide a loss of reconstructable content. Billing or aggregate metadata can describe activity without preserving the exact sequence, tool result or input needed to assess an incident. Evidence inventories should say which layer survives.

Dataset storage is useful for selected examples, but should not be assumed to preserve the complete original workflow. A forensic export needs its own manifest of included spans and linked artifacts. The existence of an indefinite dataset item is insufficient to demonstrate that manifest.

The key readiness experiment is to mark a known run, apply the intended hold/export mechanism and confirm retrieval after normal expiry. Include both pre-change and post-change cohorts. This is a proposed check of operational behavior, not a result reported by LangChain.

## Key numbers

- Base 14 days; new extended maximum 180 days from 2026-09-14 (^f1).

## Methods and limits

Current documentation; older 400-day support text is not treated as current for new traces.
