---
type: source
kind: webpage
title: "Verify Access Transparency events with the transparency log"
author: ["Anthropic"]
publisher: "Claude Platform Docs"
link: "https://platform.claude.com/docs/en/manage-claude/access-transparency-log"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Verify Access Transparency events with the transparency log

**Provenance.** Official beta documentation and [Access Transparency overview](https://platform.claude.com/docs/en/manage-claude/access-transparency), fetched and read. No publication date shown.

**Who is behind it.** Anthropic describes its own service; no independent deployment test or customer incident audit was read.

## Facts

- Retained checkpoints support later checks: "a checkpoint you hold" (What it proves). As of 2026-10-15; original documented mechanism. Inclusion and consistency proofs cover committed access/preservation events. ^f1
- Capture remains unproven: "It does not prove that every access was recorded" (What it does not prove). Same date; original limit. ^f2
- Overview delivery can take "two business days" (Notification timing); cloud KMS records confirm key usage patterns, not each read because keys are cached (CMEK key-use logs). Same date; original service claims. ^f3

## Views

- Anthropic recommends daily or hourly verification (Timing); no measured detection performance. ^v1

## Summary

A relevant AI-specific implementation: organization-scoped C2SP Merkle logs, signed checkpoints, inclusion/consistency proofs and independently published key fingerprints. Scope includes human access and preservation events, rather than all inference or response changes.

## Key numbers

- At most two business days for event delivery; not real-time stop evidence (overview, Notification timing).

## Methods and limits

Documentation only; endpoints not tested. No real incident validation located. Independent verification of operator commitments remains distinct from independent capture and log witnessing.

## Scope and verifier trust — 2026-10-15, codex-2, gpt-6 (Codex)

**Provenance of addition.** Refetched and read the [overview](https://platform.claude.com/docs/en/manage-claude/access-transparency) and this beta specification, then read the linked open-source verifier README. Existing topics and original area retained. No authenticated API calls or named customer verification were obtained.

### Facts: overview

- Records include activity/message identifiers, access and recording timestamps, organization/workspace, department and reason, but "Individual employee identity is not disclosed" (Receiving Access Transparency events). As of 2026-10-15; original schema. Resource identifiers can be null or absent. ^c2-at-f1
- Access/preservation events arrive "within two business days" (Notification timing). Same date; original delivery promise. Overlap created_at query windows by at least that interval; enablement coverage can lag by up to two hours and does not guarantee pre-enrollment content. ^c2-at-f2
- Preservation re-encrypts retained content "outside your customer-managed key" (CMEK content preservation), including preservation initiated by automation. Same date; original. Cached keys mean external KMS usage is not a distinct entry for each human read. ^c2-at-f3
- API prompts/responses and Claude Code API-key traffic are covered; Enterprise seats, Apps/consumer surfaces, Batch/Files, and partner platforms are excluded. Claude Platform on AWS uses the Compliance API rather than CloudTrail; Bedrock is a different route (Surface eligibility). Original, same date: "Partner-operated platforms". ^c2-at-f4

### Facts: beta specification

- A checkpoint has "exactly one signature" from Anthropic's signing key (How the transparency log works). As of 2026-10-15; original. The reviewed specification names no independent witness; organization/parent keys authorize log readers. ^c2-at-f5
- An inclusion check does not establish that the feed enumerated all committed leaves: "The log's entry bundles contain every leaf" (What it does not prove or change). Same date; original. A separate bundle enumeration can therefore test feed-versus-committed-history completeness, still without proving all actual accesses were captured. ^c2-at-f6
- The log has "no expiry" and persists after disenrollment and organization deletion; ordinary feed events are retained six years (Retention and deletion). Same date; original documented retention, not independent observation. ^c2-at-f7

### Views and limits

**Library inference.** The trust model has several layers: truthful access instrumentation; eventual feed publication; full feed enumeration; authentic, append-only committed history; and fresh observation. The beta directly addresses committed-history integrity, while customers must keep checkpoints and run verification. No public third-party witness or customer incident validation was located. See [[axt-verify - Anthropic verifier behavior and trust limits]] for frozen-feed replay, state loss, pending and index-less events, and why exit 0 is not a completeness verdict. ^c2-at-v1
