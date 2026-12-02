---
type: "source"
kind: "webpage"
title: "Model deprecations"
author: ["Anthropic"]
publisher: "Claude Platform Docs"
link: "https://platform.claude.com/docs/en/about-claude/model-deprecations"
accessed: "2026-10-15"
tier: 2
areas: ["AI security and control"]
topics: ["Model and API withdrawal, migration and service continuity"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Model deprecations

**Provenance.** Official live documentation, redirected from docs.anthropic.com; read definitions, notifications and platform scope on October 15, 2026.

**Who is behind it.** Anthropic's account of its service policy, not third-party assurance.

## Facts

- Deprecated models remain functional; retired-model requests fail: "Requests to retired models will fail." (“Overview”). As of access; original policy. ^f1
- Listed dates cover the Claude API, Claude Platform on AWS and Microsoft Foundry; Amazon Bedrock and Google Cloud "set their own retirement schedules" (same section). As of access; original platform distinction. ^f2
- Active deployments receive at least 60 days' notice for publicly released models (“Notifications”). Quote: "at least 60 days' notice". As of access; original routine-retirement policy. ^f3

## Views

Anthropic recommends testing replacements before retirement; no measured migration success is given. ^v1

## Summary

Platform ownership matters more than a cloud brand. Anthropic-operated services and partner-operated services can serve the same named model on different schedules. This is routine lifecycle policy, not proof an emergency withdrawal must wait 60 days.

## Key numbers

60-day normal notice; no cross-platform stop deadline (f3).

## Methods and limits

Provider documentation without invocation logs, independent endpoint tests or a descendant inventory.
