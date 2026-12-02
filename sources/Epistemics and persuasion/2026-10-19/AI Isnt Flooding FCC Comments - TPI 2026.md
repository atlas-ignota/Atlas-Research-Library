---
type: "source"
kind: "post"
title: "AI Isn’t Flooding FCC Comments (At Least Not Yet)"
author: ["Wallsten, Scott","Lovin, Nathaniel"]
issued: "2026-02-05"
publisher: "Technology Policy Institute"
link: "https://techpolicyinstitute.org/publications/artificial-intelligence/ai-isnt-flooding-fcc-comments/"
accessed: "2026-10-19"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Public-comment manipulation and AI consultation analysis"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# AI Isn’t Flooding FCC Comments (At Least Not Yet)

**Provenance.** Original detector-based audit; read the full short post and methods. It discloses that Claude Opus 4.6 Extended wrote the post using Wallsten's prompts and Lovin's analysis.

**Who is behind it.** TPI researchers; Wallsten is an economist and former FCC National Broadband Plan economics director. The analysis relies on commercial detector Pangram. No docket-specific ground-truth validation or funding disclosure appears in the post.

## Facts

- **Dockets and denominator.** IP Transition, WC 25-304: 61 comments; Space Modernization, SB 25-305/25-306: 83. Quote: "144 total comments" (What We Found). These are recent proceedings examined by February 2026, not a mass-public sample. Original audit. ^f1

- **Detector labels.** Pangram classified 131 as fully human and two as fully generated; quote: "were flagged as" (What We Found). Thirteen had some AI signal. These labels are not authenticated writing histories. Original detector output, reported February 2026. ^f2

## Views

- **Authors:** little evidence of flooding in these proceedings; they explicitly caution that detector errors and docket selection limit inference (What to Make of This). ^v1

## Summary

The audit is useful counterevidence to blanket claims of flooding. It examines all comments in two small, predominantly organizational proceedings with Pangram, including overlapping text windows. Its result is detector classification, not a measured true prevalence. The authors' suggested reconstruction of how one legal team drafted its filing is inference from scores, without author confirmation.

## Key numbers

- 61 + 83 = 144 comments; 131 human-labeled, two fully-AI-labeled, thirteen with some signal.

## Methods and limits

- Two selected dockets; imperfect detector; no known-authorship audit.
