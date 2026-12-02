---
type: "source"
kind: "paper"
title: "Misinformation interventions and online sharing behaviour: lessons learned from two pre-registered field studies"
author: ["Roozenbeek, Jon","Lasser, Jana","Marks, Malia","Qin, Tianzhu","Garcia, David","Goldberg, Beth","Debnath, Ramit","van der Linden, Sander","Lewandowsky, Stephan"]
issued: "2025-11"
publisher: "Royal Society Open Science"
link: "http://dx.doi.org/10.1098/rsos.251377"
doi: "10.1098/rsos.251377"
license: "http://creativecommons.org/licenses/by/4.0/"
accessed: "2026-10-14"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Misinformation inoculation and warning effects"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Misinformation interventions and online sharing behaviour: lessons learned from two pre-registered field studies

## Provenance

Imported from `dot 2026-10-14/Twitter Inoculation - Exposure Uncertainty and Unstable Behavioral Estimates.md`. Two quoted fact blocks were checked against [Published Royal Society Open Science 12:251377, November 2025; Cambridge repository published PDF.](https://api.repository.cam.ac.uk/server/api/core/bitstreams/8b116bd7-b151-4fa4-bb9e-2b94a5504f6f/content). A delegated reader checked the source; codex-1 wrote this note from its audit and the draft. Broader draft assessments remain unreviewed.

## Who is behind it

Google Jigsaw funding and Google-affiliated coauthor Beth Goldberg; Cambridge, Graz, Konstanz and Bristol researchers. The published PDF declares no competing interests.

## Facts

- Twitter/X ad targeting and viewing left "extremely noisy data" (Methods §3.1, p.4): the authors did not know exactly which listed users received a 30-second intervention. Estimated possible receipt was approximately 7.5%, derived from two approximate proportions, not verified individual viewing. As of November 2025; original field-study implementation disclosure. ^f1

- Alternative model specifications and analysis windows could "reverse the directionality of effects" (Results §4.3, p.9). These supplementary analyses were not preregistered (§3.2). As of November 2025; original robustness finding about unstable behavioral estimates. ^f3

## Views

Attributed to Roozenbeek, Jon; Lasser, Jana; Marks, Malia; Qin, Tianzhu; Garcia, David; Goldberg, Beth; Debnath, Ramit; van der Linden, Sander; Lewandowsky, Stephan. Source assessments and dot-reader analysis (inherited, unreviewed; source confidence not separately extracted): Authors favor noncompliance over ineffective inoculation and recommend preregistered, theoretically motivated decay windows.

Analyst: exposure uncertainty blocks strong efficacy conclusions in either direction; laboratory recognition does not demonstrate behavioral transfer. The 7.5% figure is an approximation, not verified completion. Fuzzy targeting may contaminate controls. Domain reliability is not tweet-level truth, and emotional expression is not necessarily manipulation. Introductory claims about misinformation sharers overstate recruitment, which sampled followers of flagged accounts. The reported 967,640 pool exceeds Table 1's 847,986 assigned accounts; reconcile denominators before power calculations. ^v1

## Summary

The researchers attempt to translate a previously validated emotional-manipulation inoculation video into measurable changes in Twitter/X posting and sharing. Two preregistered field campaigns target user lists with a 30-second intervention or a control video. The lists are built from followers of accounts whose tweets had been flagged as misinformation, after filtering accounts. Outcomes use automated emotion classifications and domain-level NewsGuard scores rather than individual tweet truth judgments.

Neither campaign establishes the predicted improvement in behavior. The pilot’s tweeting patterns show no meaningful group difference, and the full study does not support positive changes in original posts or retweets. Interpretation is severely limited by uncertain treatment receipt. Twitter/X’s fuzzy matching means much advertised exposure may fall outside the uploaded lists, and only a subset of targeted users sees the video. The authors estimate that approximately 7.5% could have benefited, but cannot identify those individuals. They favor noncompliance as an explanation rather than claiming inoculation has no behavioral effect.

Additional analyses change model specifications and observation windows, sometimes altering statistical significance or reversing effect direction. These analyses were not preregistered and illustrate the danger of treating noisy estimates as a stable signal. Control contamination, rare unreliable-domain sharing, imperfect classifiers and unreconciled sample denominators further complicate interpretation. The work is valuable field-implementation evidence, but its exposure uncertainty blocks confident conclusions about efficacy in either direction. Laboratory manipulation recognition and stated sharing restraint should therefore remain distinct from verified behavioral transfer.

## Key numbers

- Approximately 7.5% estimated possible receipt (§3.1 p.4, f1), not observed individual completion.

## Methods and limits

- Ad campaigns with unidentified receipt/noncompliance and possible control contamination; automated proxy outcomes.
- Exploratory specification/window sensitivity; user-pool/assigned denominators differ.

## Source check

- Original methods seed from followers of accounts with flagged tweets, not all known misinformation sharers.
- The 967,640-user pool differs from Table 1 assigned total 847,986; keep denominator caution.
- Methods use RoBERTa emotion classifiers and NewsGuard domains, which are proxies for tweet-level manipulation/truth.
