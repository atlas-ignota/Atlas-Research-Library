---
type: "source"
kind: "report"
title: "Public Comments to the Federal Communications Commission About Net Neutrality Contain Many Inaccuracies and Duplicates"
author: ["Hitlin, Paul","Olmstead, Kenneth","Toor, Skye"]
issued: "2017-11-29"
publisher: "Pew Research Center"
link: "https://www.pewresearch.org/internet/2017/11/29/public-comments-to-the-federal-communications-commission-about-net-neutrality-contain-many-inaccuracies-and-duplicates/"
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

# Public Comments to the Federal Communications Commission About Net Neutrality Contain Many Inaccuracies and Duplicates

**Provenance.** Original analysis of FCC API data, found through the later investigations and academic references. Docket identity was checked against the FCC’s [27 April 2017 fact sheet](https://docs.fcc.gov/public/attachments/DOC-344614A1.pdf). Read the report text and similarity-method footnote in the currently corrected page. The page flags corrections to its 2014 comparison and attribution of popular language; the linked concerns statement was not independently read.

**Who is behind it.** Pew Research Center researchers conducting descriptive public-opinion/data analysis. This is a computational analysis of submissions and metadata, not an identity-verification investigation. Its repeated-text estimates should not be relabeled as fake people or AI authorship.

## Facts

- **Corpus and window, FCC WC 17-108.** "From April 27 to Aug. 30, 2017" the dataset contained "21.7 million comments" electronically submitted and posted (opening section). This window differs from the later OAG's more-than-22-million description. Original API analysis, published November 2017. ^f1

- **Duplicates under a specified method.** "Of the 21.7 million comments posted, 6% were unique" (main findings). Its footnote groups texts with "a cosine similarity of at least .95" unless otherwise stated. The other 94% are repeated/similar text under this rule, not independently verified fake identities. Original, 2017 corpus. ^f2

- **Suspicious metadata.** "Some 57% of the comments utilized either duplicate email addresses or temporary email addresses" (main findings). This is a combined metadata category; it neither authenticates a person nor identifies AI-written prose. Original, 2017 corpus. ^f3

## Views

- **Pew:** bulk filing is not inherently improper, and simultaneous submissions do not establish that the site hosting a template operated the automation (discussion after the timestamp examples). Its reasoning is that third parties can reuse text and legitimate campaigns also batch submissions. ^v1

## Summary

Pew examines a defined electronic corpus using text similarity, email-domain patterns and timestamps. Its 6% unique-text result depends on grouping at cosine similarity .95, rather than exact string matching or verified authorship. Its separate 57% category combines repeated and temporary email addresses. Those measures reveal concentration and uncertain attribution, but cannot supply a fraud total by themselves.

The analysis is an important companion to OAG because it records what was observable from the public corpus before the enforcement investigation. It also explains why totals can differ across studies: its endpoint is 30 August and it excludes nonpublic phone/letter submissions. Legitimate organized campaigns may produce repeated language and batch timestamps. The report cautions against inferring the automation operator from the origin of a template. This corrected edition should be cited instead of reproducing its removed attribution or its earlier incomplete 2014 comparison.

## Key numbers

- 21.7 million electronic comments, 27 April–30 August 2017: opening.
- 6% unique under .95 cosine threshold; 57% repeated/temporary emails: findings and footnote 2.

## Methods and limits

- No direct consent records, model provenance or independent identity verification.
- Similarity, metadata anomalies and fake authorship are different classifications.
