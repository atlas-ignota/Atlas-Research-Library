---
type: source
kind: post
title: "Gemini image generation got it wrong. We’ll do better."
author: ["Raghavan, Prabhakar"]
issued: 2024-02-23
publisher: "Google"
link: "https://blog.google/products-and-platforms/products/gemini/gemini-image-generation-issue/"
accessed: 2026-10-16
tier: 1
areas: ["AI security and control"]
topics: ["Serving configuration integrity and behavior incidents"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Gemini image generation got it wrong. We’ll do better.

**Provenance.** Complete Google explanation read through fetch-source; found via the named incident. Page/document title is “Gemini image generation got it wrong. We'll do better.”; punctuation normalized in metadata. No DOI/arXiv identifier.

**Who is behind it.** Google senior vice president explaining his company’s failure. High operational proximity but a reputational incentive; no underlying incident log or independent root-cause review.

## Facts
- Google says it disabled people generation in the Gemini app, built over Imagen 2 (§opening; What happened, “temporarily paused”). Original acknowledgement, as of February 23, 2024. Scope is a feature, not all Gemini inference. ^f1
- The post identifies diversity tuning that overgeneralized and excessive refusals (§What happened, “two things”). Original developer explanation, as of February 23; no specific offending update/build date is disclosed. ^f2

## Views
- Raghavan promises “extensive testing” before restoration (§Next steps), while acknowledging residual errors. No public pass threshold, incident-rate target or monitoring cadence is supplied. ^v1

## Summary
Library interpretation: disablement and successful replacement should be timed separately. The public record explains the behavioral failure but does not let an outsider reproduce the release decision or know when the defective configuration first reached users.

## Key numbers
- The post’s three-weeks-earlier launch reference is anchored independently in [[Bard image generation launch - February 2024]]. It cannot timestamp an intervening tuning change.

## Methods and limits
No latency, internal detection time or first outside-report timestamp. [[Gemini historical-image acknowledgement - February 21 2024]] and [[Gemini people-generation pause announcement - February 22 2024]] provide more precise public clocks. Full text wanted: original download checked, but no redistribution license established for the automatically published library; limited summary retained.
