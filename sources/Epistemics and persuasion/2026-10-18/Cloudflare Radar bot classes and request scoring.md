---
type: "source"
kind: "webpage"
title: "Bot classes — Cloudflare Radar docs"
author: ["Cloudflare"]
publisher: "Cloudflare developer documentation"
link: "https://developers.cloudflare.com/radar/concepts/bot-classes/"
tier: 2
accessed: "2026-10-18"
areas: ["Epistemics and persuasion"]
topics: ["Web crawler and automated-request traffic measurement"]
found-by: "codex-2"
written-by: "gpt-6.1-sol"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Bot classes — Cloudflare Radar docs

**Provenance.** Original live documentation, fetched alongside the linked [Bot scores](https://developers.cloudflare.com/bots/concepts/bot-score/) explanation. Radar page says last updated April 20, 2026; linked scoring page August 26, 2026. These update stamps are not treated as first publication dates.

**Who is behind it.** Cloudflare defines the classifications used in its own product. This is authoritative for the definition, not independent evidence of accuracy.

## Facts
- Radar calls scores 1–29 bot traffic: "Scores between 1 and 29"; scores 30–99 are likely human (Bot classes). As read October 18, 2026; original operational definition. ^f1
- The linked scoring page assigns a score to a request: "how likely that request came from a bot" (Overview). Sessions can contribute features, but the scored/output unit remains a request. ^f2
- A score of zero means "did not evaluate the request" (Bot scores, Not computed), not that it was human. As read October 18, 2026; original documentation. ^f3

## Views
- Cloudflare recommends periodically checking score-based rules because model updates can shift scores (Machine learning). Its explanation does not quantify historical comparability or independent accuracy. ^v1

## Summary
Radar's bot/human split is a classification threshold rather than verified identity. The scoring documentation describes malicious-fingerprint heuristics, supervised machine learning on headers/browser/session signals and JavaScript detection. It also documents possible false positives when corporate proxies strip user-agent headers. The operational product has more categories than the simple Radar split; verified bots, uncomputed scores and scored humans should not be collapsed casually.

## Key numbers
- Radar threshold: 1–29 likely automated; 30–99 likely human. Zero is uncomputed in the linked scoring documentation (f1–f3).

## Methods and limits
No measured sensitivity, specificity, calibration curve or representative confusion matrix is supplied in these pages. The session information used by a detector does not turn published request shares into session or account shares.
