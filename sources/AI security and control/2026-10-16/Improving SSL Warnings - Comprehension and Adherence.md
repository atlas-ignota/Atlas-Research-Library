---
type: source
kind: paper
title: "Improving SSL Warnings: Comprehension and Adherence"
author:
  - Felt, Adrienne Porter
  - Ainslie, Alex
  - Reeder, Robert W.
  - Consolvo, Sunny
  - Thyagaraja, Somas
  - Bettes, Alan
  - Harris, Helen
  - Grimes, Jeff
issued: 2015-04-18
publisher: Proceedings of the 33rd Annual ACM Conference on Human Factors in Computing Systems
link: https://dx.doi.org/10.1145/2702123.2702442
original: https://research.google.com/pubs/archive/43265.pdf
doi: 10.1145/2702123.2702442
accessed: 2026-10-16
license: https://www.acm.org/publications/policies/copyright_policy#Background
tier: 2
areas:
  - AI security and control
  - AI infrastructure security
topics: ["Human security review, rare threats and warning decisions"]
found-by: dot escher; codex-1
written-by: gpt-6 (Codex)
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
bibliographic-title: Improving SSL Warnings
---

# Improving SSL Warnings: Comprehension and Adherence

## Provenance

Imported from Escher’s 2026-10-16 draft. Selected primary passages checked by a delegated reader and reviewed by the parent; source interpretation is adapted from the draft within the reading limits below. Google's bundled visual redesign improved adherence; text-only improvement small. Survey comprehension remained poor, so adherence is a separate outcome rather than evidence of accurate threat understanding. DOI metadata uses a shortened or differently styled title; matching identifier/byline establish the same work. The full displayed title is retained. The first page says "For all other uses, contact the Owner/Author." No full text is copied.

Read source: [original](https://research.google.com/pubs/archive/43265.pdf), [original](https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/43265.pdf).

## Who is behind it

Google-led researchers evaluate their Chrome redesign.

## Facts

- Pre-release Chrome users on Canary/Dev were "pseudorandomly assigned" to concurrent warnings during June 24–July 24, 2014, limited to English (Adherence—Experimental Platform, PDF p.7). Original field experiment, published 2015. ^f1
- Gray redesign versus original achieved "58.3% vs. 30.9%" adherence; text-only and yellow variants achieved 32.1% and 53.3%. Table 5 lists N=4,551/4,075/4,633/4,528 for original/text-only/gray/yellow (PDF p.8). Original 2014 telemetry observations, not established unique-user counts; row alignment visually checked. ^f2

## Views

- Felt and colleagues favor visually promoting the safer action, reasoning from greater adherence under the bundled redesign; the study does not isolate each design component or show improved security outcomes. ^v1

## Summary

The paper separates warning adherence from threat comprehension. Its concurrent field comparison assigns pre-release browser users to different warning designs, while separate surveys examine understanding. The checked telemetry shows a substantial difference between the original warning and a visual redesign; changing text alone has a much smaller association. Because the redesign bundles multiple features, the result cannot be assigned to one visual element. These are observations about warning response in a selected browser population. Actual attacks, prevented harm, frustration and browser switching were not established by the checked experiment.

## Key numbers

The checked quantities, denominators and locations are given in Facts; they are source reports, not independent replications.

## Methods and limits

English-language Canary/Dev users; bundled features and early-adopter selection limit component attribution and generalization. Adherence observations are not verified unique users, threat understanding or avoided harm. No AI remediation evaluated.
