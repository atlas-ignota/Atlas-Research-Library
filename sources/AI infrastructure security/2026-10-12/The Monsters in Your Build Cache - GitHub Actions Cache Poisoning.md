---
type: source
kind: post
title: "The Monsters in Your Build Cache - GitHub Actions Cache Poisoning"
author: ["Khan, Adnan"]
issued: 2024-05-06
publisher: "Adnan Khan - Security Research"
link: "https://adnanthekhan.com/2024/05/06/the-monsters-in-your-build-cache-github-actions-cache-poisoning/"
accessed: 2026-10-12
tier: 2
areas: ["AI infrastructure security"]
topics: ["Covert egress and cross-run channels from agent sandboxes"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The Monsters in Your Build Cache - GitHub Actions Cache Poisoning

**Provenance.** Original researcher disclosure; cache mechanics, Angular demonstration and January 23, 2025 correction read. Exploit instructions omitted.

**Who is behind it.** Security researcher describing bounty work; promotional rhetoric and dissatisfaction with vendor triage.

## Facts

- Initial Angular workflow had permissions "restricted to read-only" (Bug Background). Original March 2024 test; separate cache credentials still permitted poisoning. ^f1
- A scheduled workflow ran a command from "my poisoned" package manifest (Success…but I broke everything). Original March 2024 production test; stale contents broke builds. ^f2
- January 2025 correction: "you can no longer write to the cache after the workflow job finishes" (Introduction). Researcher's update, not a current 2026 token guarantee. ^f3

## Views

- Khan recommends keeping untrusted execution out of shared default-branch cache authority (Key Takeaways); no measured mitigation comparison. ^v1

## Summary

Eviction and replacement circumvented entry immutability. Fresh runner environments did not prevent communication through restored dependencies. Source and artifact attestations do not, by themselves, authenticate every build input. Compare [[Control GitHub Actions cache access with cache-mode]] for later service-side restrictions.

## Key numbers

- Production poisoning March 9, 2024; Google acceptance March 11 (Disclosure Timeline).

## Methods and limits

Researcher account; narrative/screenshots, not rerun here. Historical six-hour attack window is superseded.
