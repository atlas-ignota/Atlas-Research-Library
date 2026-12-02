---
type: source
kind: post
title: "How to revoke federated users’ active AWS sessions"
author: ["Howard, Matt"]
issued: 2023-01-16
publisher: "AWS Security Blog"
link: "https://aws.amazon.com/blogs/security/how-to-revoke-federated-users-active-aws-sessions/"
accessed: 2026-10-12
tier: 2
areas: ["AI infrastructure security"]
topics: ["Credential revocation and delegated authority for AI agents"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# How to revoke federated users’ active AWS sessions

**Provenance.** Read federation, role-chaining and organization-policy sections. Published 2023-01-16; update 2023-02-06 retained in the same work.

**Who is behind it.** Howard is an AWS Principal Technical Account Manager. Provider-authored implementation guidance.

## Facts

- IdP changes do not invalidate AWS sessions: "won’t invalidate" (introduction); temporary sessions default to one hour and configure up to 12 hours (Session duration overview). As of the read 2023 edition; original provider documentation. ^f1
- Role chaining can preserve "cached credentials for the second role" despite first-role/session-name denial (Revoke active sessions when role chaining). Same edition; original documented scenario. ^f2
- SourceIdentity "cannot be changed during the role session" and persists across chaining (same section). Same edition; original mechanism. ^f3

## Views

AWS recommends SourceIdentity-based tracing/denial, or explicit second-role session revocation when unavailable; organization management accounts need IAM policies because SCPs exclude them. Prescriptive, without measured reliability. ^v1

## Summary

Delegation creates distinct sessions. Tracing the initiating identity can improve targeting, but neither an upstream IdP action nor a first-role rule necessarily covers downstream assumptions.

## Key numbers

Default temporary session: one hour; configured maximum up to 12 hours (Session duration overview). Not a guarantee for every chained session.

## Methods and limits

Worked human-federation example; independent identities and already-created compute require separate controls.
