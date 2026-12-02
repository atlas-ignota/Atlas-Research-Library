---
type: source
kind: webpage
title: "axt-verify"
author: ["Anthropic"]
publisher: "GitHub - anthropics"
link: "https://github.com/anthropics/axt-verify"
accessed: 2026-10-15
license: "Apache-2.0"
tier: 1
areas: ["AI security and control"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# axt-verify
**Provenance.** Official public repository README, fetched in raw Markdown and read, following the beta documentation. Edition is main as retrieved 2026-10-15; no immutable commit was verified. Full text below preserves the README only, not a source-code audit.

**Who is behind it.** Anthropic's own Go verifier. Open source permits independent inspection, but this reading did not identify an external security audit or named production verifier operator.

## Facts

- The tool checks "every Access Transparency event the Compliance API serves" against the committed log (opening). As of 2026-10-15; original documented behavior. It expressly cannot prove that the feed showed every committed leaf. ^f1
- Without an independent timestamping party, "a targeted replay of a stale checkpoint together with a frozen feed is not detectable from the client side" (Limits). Same date; original limitation. ^f2
- Exit 0 means "Nothing failed"; it can include pending and not-logged events (Run, exit-status table). Same date; original. Pending events in run fail only after the default 24-hour grace; null-index events are reported without failing. ^f3
- "Deleting the state file re-baselines the next run" (Security considerations). Same date; original. A first run can return 0 while establishing a new baseline; it cannot detect previous rollback. ^f4
- "All organizations' logs are signed by the same key" (How verification works). Same date; original; the locally expected organization origin distinguishes the logs. The release pins a key; flags/environment can override that trust anchor. ^f5

## Views

- Anthropic recommends hourly scheduling, retaining checkpoint archives, comparing across runs and machines, and escalation for unexplained frozen growth (Run; Limits). No measured detection performance. ^v1

## Summary

The verifier turns a provider's append-only commitment into something a customer can check on customer-controlled infrastructure. It authenticates the checkpoint and organization origin, verifies consistency with retained history, and reconstructs each served event's leaf for an inclusion check. The normal run re-reads a seven-day overlap and retains progress; an events-file command can check exports, including an auditor's sample. Failure output can preserve both inconsistent checkpoints and the supplied proof.

The documented behavior makes operational configuration part of the assurance boundary. The verifier can report success while some events remain pending or have no index. Review the outcome arrays rather than treating exit 0 as a claim that every access was logged. Protect state and archived checkpoints: deletion establishes a new baseline and discards the previous history anchor. Protect key overrides and deployment configuration for the same reason.

The private, organization-scoped log has no independent timestamping or public-witness arrangement identified in this README. A frozen old checkpoint and frozen feed can continue to verify. Comparing independently held checkpoints can reveal inconsistent views when compared, but it does not force new accesses to be captured. The verifier is also not a feed-completeness enumerator: inspecting all entry bundles is a separate task described by the platform documentation.

## Key numbers

- Seven-day normal overlap; default pending grace 24h; event-file wait up to one minute (Run/Event outcomes).
- Eleven canonical leaf keys in schema v1; shared signing key, organization-specific origin (How verification works).
- Go 1.26+ (Install). These are documented defaults/prerequisites, not test results.

## Methods and limits

README read, not compiled or run. No API credentials or actual customer log obtained. Dependency-bot pull requests establish maintenance activity, not independent incident validation. Cryptographic history consistency, feed enumeration, event-capture completeness and semantic truth remain distinct questions.
