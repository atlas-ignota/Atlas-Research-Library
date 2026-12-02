---
type: "source"
kind: "paper"
title: "Causal Insights into Parler's Content Moderation Shift: Effects on Toxicity and Factuality"
author: ["Kumarswamy, Nihal","Singhal, Mohit","Nilizadeh, Shirin"]
issued: "2025-04-22"
publisher: "Proceedings of the ACM on Web Conference 2025"
link: "https://doi.org/10.1145/3696410.3714865"
doi: "10.1145/3696410.3714865"
arxiv: "2310.08844"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 1
bib: "verified"
accessed: "2026-10-17"
areas: ["AI infrastructure security"]
topics: ["Infrastructure deplatforming and service migration"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Causal Insights into Parler's Content Moderation Shift: Effects on Toxicity and Factuality

**Provenance.** Bib DOI verified published title/authors/date. Read arXiv2310.08844 v2 PDF (February 4, 2025), whose title matches publication. ArXiv abstract page still uses the earlier title *Impact of Stricter Content Moderation on Parler's Users' Discourse*; this is one work, not two notes. Causal Insights into Parler Content Moderation Shift - Full text.

**Who is behind it.** UT Arlington/Northeastern security researchers; Singhal's work was done at UT Arlington and he shares lead contribution with Kumarswamy. Author manuscript states CC BY4.0. No funding detail independently verified here.

## Facts

- Post-return corpus contains "17,389,610 parleys from 432,654 active users", February 2021–January 2022 (§3.1,p.3). Original collection attempts to revisit four million pre-shutdown sampled accounts; unobserved users may be inactive, renamed, deleted or private. ^f1
- Difference-in-differences compares Parler with random English Twitter posts to control offline events (§3.3,pp.4–5). Authors report "significant decreases in Toxicity, Severe Toxicity, Profanity, Threat, Insult, and Identity Attack" (§4.1,p.5). Original classifier-based findings, not a human audit of all posts. ^f2
- Linked-source factuality increased and conspiracy/pseudoscience links fell, while questionable-source links increased (§4.2,pp.7–8). Quote anchor: "questionable". Original outcomes use MediaBiasFactCheck domain labels, not truth adjudication of each post. ^f3

## Views

- Authors interpret moderation changes following reinstatement as beneficial for surviving users' discourse, conditional on their quasi-experimental controls. Twitter's ability to absorb the same offline shocks without relevant policy changes is an assumption, not demonstrated isolation of a hosting effect. ^v1

## Summary

This study complements the Nielsen audience paper: it examines content among users who returned rather than substitution to other platforms. It links replatforming and stricter moderation to reduced machine-scored toxicity and changes in shared-source labels. That allows infrastructure denial to have indirect policy effects even after service recovers, but the outcome is not proof of durable suppression of a community.

## Key numbers

- 17,389,610 posts,432,654 active users, February 2021–January 2022 (§3.1,p.3).
- Six toxicity dimensions decrease in the authors' model (§4.1,p.5); table coefficients omitted because row/column alignment was not visually checked.

## Methods and limits

- Survivor sample, Perspective classifier bias, no comment analysis or off-platform outcomes.
- Conclusion misdates app-store removals to January 12; use provider letters and contemporary reports for chronology.
- Do not combine results from old arXivv1 abstract with the revisedv2 paper.
