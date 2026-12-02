---
type: "source"
kind: "paper"
title: "Pioneering Bot Detection on Polish Reddit at the Comment Level"
author: ["Matyjaszek, Karmela"]
issued: 2026
publisher: "Proceedings of the 19th Conference of the European Chapter of the Association for Computational Linguistics (Volume 4: Student Research Workshop)"
link: "http://dx.doi.org/10.18653/v1/2026.eacl-srw.65"
doi: "10.18653/v1/2026.eacl-srw.65"
license: "https://creativecommons.org/licenses/by/4.0/"
bib: "verified"
tier: 2
accessed: "2026-10-18"
areas: ["Epistemics and persuasion"]
topics: ["Social bot prevalence and detection"]
found-by: "codex-2"
written-by: "gpt-6.1-sol"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Pioneering Bot Detection on Polish Reddit at the Comment Level

**Provenance.** Original EACL Student Research Workshop paper, found while searching for non-X bot estimates. Read abstract, related work, sampling, annotation and temporal evaluation in [publisher PDF](https://aclanthology.org/2026.eacl-srw.65.pdf). DOI verified with bib; PDF gives March 26, 2026 while lookup gives year only.

**Who is behind it.** Karmela Matyjaszek, University of Gdansk. Academic detector development rather than platform self-report; dataset construction intentionally seeks overt bots, creating strong limits on prevalence generalization.

## Facts
- The selected corpus contains 40,791 comments from 1,418 authors; 411 authors are bot-labeled (29%), and 23,662 comments bot-labeled (58%) (§3.2, p. 884). The text explicitly says "58% of all comments" within this dataset. Original annotated counts, not Reddit-wide shares. ^f1
- Comments through November 2025 were selected from about ten million Polish-community comments when names/text contained bot disclosures or beep/boop-type strings (§3.2). The source targets "overt, non-malicious bots". This deliberately enriched sample cannot estimate general Polish-Reddit or whole-Reddit prevalence. ^f2
- Annotation uses internal comment review and external account/context checks; four authors had mixed bot/human comments (§3.3, pp. 884–885): "Four accounts exhibited mixed activity". Original annotation rule and outcome. ^f3

## Views
- Matyjaszek argues that language, community conventions and comment-level features matter for detection, and that Twitter-trained or troll-list-trained detectors can transfer poorly (related work and discussion). These arguments concern measurement validity, not a new global bot census. ^v1

## Summary
The study builds a comment-level classifier and evaluates transfer from pre-2025 data to January–November 2025. It is valuable evidence about platform-specific measurement and mixed automation. Its headline 58% bot-comment prevalence describes a disclosure-selected training corpus; even the 29% author share is conditional on that selection. Neither number should populate a table of platform-wide bot estimates. Benign utility bots are included, unlike methods restricted to malicious impersonation.

## Key numbers
- Selected corpus: 40,791 comments; 1,418 authors; 58% bot comments and 29% bot-labeled authors (§3.2; f1). Counts checked in prose.

## Methods and limits
Bot-like wording helps select the corpus and also supplies model features. Strong within-corpus prediction therefore does not establish performance against concealed bots in a random population. No representative current Reddit bot-account share established here.
