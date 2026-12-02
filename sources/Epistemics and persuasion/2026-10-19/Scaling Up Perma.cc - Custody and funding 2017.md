---
type: "source"
kind: "paper"
title: "Scaling Up Perma.cc: Ensuring the Integrity of the Digital Scholarly Record"
author: ["Dulin, Kim","Ziegler, Adam"]
issued: "2017-05"
publisher: "D-Lib Magazine"
link: "https://doi.org/10.1045/may2017-dulin"
doi: "10.1045/may2017-dulin"
tier: 2
bib: "verified"
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["Web reference rot and archival coverage"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Scaling Up Perma.cc: Ensuring the Integrity of the Digital Scholarly Record

**Provenance.** Original D-Lib article, followed from Perma citation searches and read in full. DOI helper verifies the work. This is an implementation/funding report, separate from the 2014 empirical study.

**Who is behind it.** Dulin directed Harvard's Library Innovation Lab; Ziegler was its managing director. Both report on their own service. The article describes IMLS support and promotes expansion; statements of success are developer assessments rather than an independent preservation audit.

## Facts

- IMLS awarded a two-year grant of $782,649 in June 2016: "$782,649" (§1, The Link Rot Problem). Original project account, as of May/June 2017. ^f1
- Libraries act as registrars who validate users and support adoption: "Libraries serve as Perma.cc" registrars (§2, Why This Tool?). Original governance description, not proof every registrar independently stores copies. ^f2
- Internet Archive backup integration was reported complete, while local LOCKSS work remained experimental: "that integration is now complete" and "two local LOCKSS boxes" (§4, Work Completed to Date). Original 2017 implementation report; neither sentence establishes geographically independent production replicas at every partner library. ^f3
- The service reported having saved "nearly a half million links" (§5, Future Work). Original approximate cumulative output by May/June 2017, not a retention or recoverability measurement. ^f4

## Views

- Dulin and Ziegler propose commercial subscriptions to subsidize free academic use and expect library partnership storage to strengthen durability. The paid model and a broader LOCKSS network are plans whose long-run success is not tested here (§§3–5). ^v1

## Summary

This implementation account explains who operates and funds a purpose-built citation archive. Perma lets authors and editors deliberately capture the material they intend to cite and add an archival URL. Libraries serve as trusted registrars, onboarding and validating users. Harvard's Library Innovation Lab received a two-year $782,649 IMLS grant in June 2016 to improve technical capacity and extend use beyond legal scholarship (§1; f1).

By publication in May/June 2017, the authors report cloud migration, completed backup integration with Internet Archive and experiments with two local LOCKSS boxes (§4; f3). These details are more informative about actual custody than a generic claim of distributed library preservation. They describe a mix of completed integration and ongoing experiments; a registrar network is not automatically a network of independently maintained preservation copies.

The service had saved nearly half a million links (§5; f4), but this is an output count. The article does not test whether captures are complete, readable after failure, or recoverable if both Harvard and Internet Archive are unavailable. It describes a future paid service intended to subsidize free academic use, with market testing and further library outreach still to come. Its historical architecture and sustainability plans are relevant evidence, while current prices, partner counts and storage topology require newer records.

## Key numbers

- $782,649 over two years, awarded June 2016; nearly half a million saved links by the 2017 report (§§1, 5).

## Methods and limits

- Operator account of a grant-funded project, without independent durability tests or audited long-run costs.
- Its shorthand summaries of prior rot studies sometimes change the unit from links to cases/articles; use the original studies' denominators instead.
