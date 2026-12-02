---
type: source
kind: paper
title: "The Deletion Remedy"
author: ["Wilf-Townsend, Daniel"]
issued: 2024
publisher: "Elsevier BV"
link: "http://dx.doi.org/10.2139/ssrn.4933011"
doi: "10.2139/ssrn.4933011"
accessed: 2026-10-16
tier: 2
areas: ["AI security and control"]
topics: ["Auditing model-weight custody and retirement"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# The Deletion Remedy

**Provenance.** Read the final 2025 journal edition, 103 North Carolina Law Review 1809–1858, especially introduction and pp.1852–1855. Frontmatter follows bib's verified SSRN record (2024); this is an earlier version of the same work. Final edition: https://northcarolinalawreview.org/wp-content/uploads/sites/5/2025/09/4-Wilf-Townsend_FinalForPrint.pdf . No journal DOI was supplied by the final page.

**Who is behind it.** Georgetown law professor Daniel Wilf-Townsend. Supports calibrated deletion remedies while criticizing possible disproportionality. Doctrinal argument, not a technical audit or adjudicated model-recall holding.

## Facts

- Footnote 224 explains the central reach problem: "Court orders typically do not bind someone who was not party to the litigation" (p.1853), citing Taylor v. Sturgell, 553 U.S. 880, 892–95 (2008). As of final 2025 edition; author's legal analysis repeating the cited general nonparty rule and its limited exceptions. The cited opinion was not read in this run. ^f1

## Views

- Wilf-Townsend argues that widely dispersed open weights can make an individual deletion lawsuit ineffective: ordering the developer to delete is not itself an order binding unrelated holders (fn.224, pp.1852–1853). His LLaMA example is hypothetical, not an actual adjudicated recall. ^v1
- He recommends proportionality, culpability, hardship/public-interest balancing and adequate narrower alternatives (introduction; Part IV). He reasons that whole-or-part training language can destroy a very valuable model for a small unlawful input, while continued use can still harm many people. No universal threshold is offered. ^v2

## Summary

This article challenges the idea that deleting an affected model is always a proportionate or complete remedy. The article accepts that source-data destruction and monetary penalties can leave a company benefiting from wrongdoing. Its concern is that an unqualified whole-or-part rule may also require destroying assets whose value or harmful behavior is only weakly connected to the unlawful data.

Once weights circulate, the original provider may no longer control their use. A lawsuit's order typically binds parties and qualifying related actors rather than every unrelated holder. The author therefore doubts whether individual litigation can end ongoing harms from widely distributed open weights. He does not argue that no legal tool could ever reach recipients; the point is the limitation of the particular party-directed mechanism and the need to examine exceptions and other remedies.

His discussion of alternatives treats model editing, output constraints and related measures as choices with practical limitations. It does not report a regulator accepting machine unlearning as independently verified fulfillment of a destruction order. The article is useful for separating two design questions: which artifacts and parties a remedy should reach, and whether the available legal/technical mechanism can achieve that scope.

## Key numbers

- Footnote 224, final pp.1852–1853: direct open-weight/nonparty discussion.
- No empirical coverage fraction or successful distributed-copy retirement measured.

## Methods and limits

Doctrinal and equitable analysis, with hypothetical scenarios. Final edition contains later discussion than the verified 2024 SSRN metadata; both versions are listed in this one note. No case-specific legal conclusion about an independent host is inferred.
