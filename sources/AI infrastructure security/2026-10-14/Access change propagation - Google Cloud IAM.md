---
type: source
kind: webpage
title: "Access change propagation"
author: ["Google Cloud"]
publisher: "Google Cloud IAM documentation"
link: "https://docs.cloud.google.com/iam/docs/access-change-propagation?hl=en"
accessed: 2026-10-14
license: "CC BY 4.0; code samples Apache 2.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Credential revocation and delegated authority for AI agents"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Access change propagation

**Provenance.** Google's original propagation guidance, found by searching for measured service-account revocation. Read the entire article, including all three table rows and qualifications. Footer updated 2026-10-13; initial issue date absent. Full text: Access change propagation - Google Cloud IAM - Full text.

**Who is behind it.** Google documents its own authorization service. This is authoritative operational guidance, with no experiment, measurement population, percentile definition or service-level commitment supplied.

## Facts

- IAM access changes are eventually consistent: "principals might still be able to use a recently revoked role or a recently denied permission" (opening paragraph). As of 2026-10-13 update; original provider documentation. ^f1
- Direct allow/deny policy edits take "Typically 2 minutes, potentially 7 minutes or longer" (table, Change a policy). Same as-of date; provider estimate, explicitly open-ended rather than a seven-minute ceiling. ^f2
- Group and nested-group membership edits each take "Typically several minutes, potentially hours or longer" (table, corresponding rows). Same as-of date; original provider estimates. ^f3
- "adding a principal to a group propagates faster than removing a principal from a group" in general; ordinary group changes also generally propagate faster than nested-group changes (qualifications after table). Same as-of date; original guidance, without a quantified ratio. ^f4

## Views

- Google recommends planning access changes using these estimates. Its reasoning is asynchronous propagation of authorization state; no numerical confidence level is given. ^v1

## Summary

The relevant delay depends on which state the operator changes. Editing a policy directly, changing group membership, and changing a nested group's membership are separate treatments. Google's estimates apply to authorization changes rather than to the lifetime or cryptographic validity of an issued bearer token. The opening paragraph explicitly includes revocation and denial, so the table cannot be dismissed as guidance only about slow permission grants.

For direct policy edits the ordinary expectation is about two minutes, while the slower allowance begins at seven minutes and has no stated end. For group-mediated access, the allowance extends to hours or longer. The removal path can also be slower than the addition path, and nesting tends to add delay. These distinctions matter when selecting an emergency containment action: removing an identity from a convenient administrative group may have different timing from directly denying its access.

**Library interpretation:** these are reasons to include group structure and change type in a revocation experiment, not measurements of a slow-tail distribution. The page does not identify p95, p99, an observed maximum, a trial count, regional coverage, or failure conditions. It also does not describe service-account disablement, key deletion, federation-pool disablement, established connections or termination of jobs already authorized. Those require separate evidence.

## Key numbers

- Direct policy edit: typical 2 minutes; potentially 7 minutes or longer (table; ^f2).
- Group and nested-group membership: typical several minutes; potentially hours or longer (table; ^f3).

## Methods and limits

Provider estimates only. No statistical denominator or end-to-end stopping measurement. The HTML helper initially redirected to French; the explicitly English `?hl=en` edition was fetched and read for both this note and the complete article reproduction. No update date has been substituted for an issue date.
