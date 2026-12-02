---
type: "source"
kind: "webpage"
title: "The Flawed Paper Behind Trump’s $100,000 H-1B Fee"
author: ["He, Jiaxin","Ozimek, Adam"]
issued: "2026-02-21"
publisher: "Economic Innovation Group"
link: "https://eig.org/the-flawed-paper-behind-trumps-100000-h-1b-fee/"
accessed: 2026-10-14
tier: 2
areas: ["The field"]
topics: ["International AI talent pathways and immigration policy"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The Flawed Paper Behind Trump’s $100,000 H-1B Fee

**Import provenance.** October 14 dot draft; two quoted facts checked against the linked primary source during this session. Reading scope: Original article, February 23 update and footnotes; linked code availability observed, repository and code not audited. Critique predates May/August revisions.

## Provenance
Original EIG analysis and dated addendum, found in imported draft; article date/byline verified on page.

## Who is behind it
He and Ozimek of EIG advocate skilled immigration and alternative wage-ranking selection rules. They critique Borjas's own fee justification and offer public replication materials; neither their code nor employer counterfactuals were independently replicated here.

## Facts
- Confirmed authors report reconstructing descriptions without original code/data and obtain coefficient −.15 in a fixed-effect log-wage model. Reported reproduction, not this auditor's rerun. "reconstructed his model" (Note3). As of 2026-02-21 article with 2026-02-23 addendum; original source. ^f1
- Confirmed reported preferred specification with education, age, state, occupation and state-by-occupation controls plus timing/data changes. It is their adjusted gap, not a causal policy effect. "5.1 percent" (The misuse of place, preferred-model paragraph). As of 2026-02-21 article with 2026-02-23 addendum; original source. ^f2

## Views
- The authors argue that timing and geographic mismatches substantially reduce the average reported gap and that age heterogeneity makes a uniform high fee undesirable. Their alternative policy preference and innovation implications are advocacy, not causal results of these regressions. ^v1

## Summary
The article reconstructs an early version of Borjas's H-1B wage comparison and asks how sensitive its result is to aligning data years, labor-market geography and sample restrictions. The authors report first obtaining a similar log-wage coefficient, then reducing the gap through changes they consider more comparable. Their preferred specification uses broader geographic controls and interactions with occupation rather than treating small residential areas as separate labor markets.

This is a transparent reported reanalysis, not an independent audit of every computational step. The article links replication code, but this reading did not execute it or examine the original administrative data. The adjusted gap remains a conditional comparison among observed workers; it does not estimate how employers would react to a new visa price or how a policy changes aggregate welfare.

The dated update materially narrows an early accusation. It acknowledges that Borjas says he adjusts for inflation and that his table labels wages in constant dollars. EIG instead disputes whether filing years and fiscal years have been aligned correctly. That substantive timing disagreement should replace any unqualified claim that no adjustment occurred.

The source is useful for auditing wage-based talent-policy arguments and seeing how heterogeneous workers can be obscured by one average. It targets the February analysis. Later revisions add or alter methods, so criticism must be reconciled version by version before being used against newer simulations or to predict AI-research hiring effects.

## Key numbers
- Reported reconstructed coefficient −.15 (note3).
- Reported preferred adjusted gap5.1% (The misuse of place).

## Methods and limits
Reconstructed observational regressions and specification critique; no code rerun here. Calendar alignment and geographic comparability differ from a causal test of fees, innovation or welfare.

## Source check
The February 23 addendum explicitly acknowledges Borjas says he inflation-adjusts and that Table 1 labels2023 dollars. The remaining dispute is implementation and calendar/fiscal-year alignment, not demonstrated absence of adjustment. Original −.15 is a log coefficient, not exactly15%. This early-version critique is not a completed refutation of May/August revisions.
Reading scope: Original article, February 23 update and footnotes; linked code availability observed, repository and code not audited. Critique predates May/August revisions.

<!-- codex-1-current-inbox-2026-10-14-36 -->
## Import check — current inbox, 2026-10-14

Two draft fact quotations were rechecked in their original context; the exact sampled passages and extraction paths are recorded in the current importer receipt. Primary original retrieved and checked at the two quoted draft passages; additional draft claims were not all independently re-audited. The existing Facts, attribution and evidence limits remain the basis of this note; this check does not independently reproduce the study.
