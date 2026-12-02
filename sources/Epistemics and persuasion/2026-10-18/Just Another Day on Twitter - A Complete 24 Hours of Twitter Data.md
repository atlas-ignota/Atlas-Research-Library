---
type: "source"
kind: "paper"
title: "Just Another Day on Twitter: A Complete 24 Hours of Twitter Data"
author: ["Pfeffer, Jürgen","Matter, Daniel","Jaidka, Kokil","Varol, Onur","Mashhadi, Afra","Lasser, Jana","Assenmacher, Dennis","Wu, Siqi","Yang, Diyi","Brantner, Cornelia","Romero, Daniel M.","Otterbacher, Jahna","Schwemmer, Carsten","Joseph, Kenneth","Garcia, David","Morstatter, Fred"]
issued: "2023-06-02"
publisher: "Proceedings of the International AAAI Conference on Web and Social Media"
link: "http://dx.doi.org/10.1609/icwsm.v17i1.22215"
doi: "10.1609/icwsm.v17i1.22215"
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

# Just Another Day on Twitter: A Complete 24 Hours of Twitter Data

**Provenance.** Original ICWSM paper, found through Varol's methods bibliography. Read data collection, active-user and bot-prevalence sections in [author-hosted PDF](https://varollab.com/data/publications/files/2023-twitterdata-icwsm.pdf). Bib verified title and authors. [Publisher edition](https://ojs.aaai.org/index.php/ICWSM/article/view/22215) is the same work.

**Who is behind it.** Multi-institution computational social science team led by Jürgen Pfeffer; Varol is also a detector developer. Collection uses external Academic API access, not privileged Twitter identity records.

## Facts
- The observed day yielded 374,937,971 tweets from "40,199,195 accounts" (pp. 1074–1075). Original posting-account dataset, not DAU including readers. ^f1
- BotometerLite scores over 0.5 flag "nearly 20%" of these active accounts (p. 1076); the text says "scores above 0.5". Original classifier estimate; this is an account share, not tweet share. ^f2
- Explicit collection endpoints are September 20, 2022, 15:00:00 UTC through September 21, 14:59:59 UTC (p. 1074). Collection began "10 minutes after" tweet creation, omitting material unavailable by then. The abstract instead says starting September 21; retain the methods' explicit endpoints. ^f3

## Views
- The authors argue that full platform database access is needed for a fair total-account assessment because streams miss passive and follower-only accounts (p. 1076). The dataset is a reproducible activity baseline rather than ground-truth personhood. ^v1

## Summary
Eighty Academic API collection processes divided a day into one-second tasks to reduce temporal skew. Coverage is much broader than a small keyword stream, but availability ten minutes later is its actual inclusion criterion. One day cannot describe all months, and a classifier score does not verify ownership or full automation. The study makes its posting-account denominator explicit.

## Key numbers
- 374,937,971 tweets; 40,199,195 posting accounts; nearly 20% above score 0.5 (f1–f2).

## Methods and limits
No passive accounts, current-X extrapolation or independent automation census. Full text unavailable: plain "All rights reserved" and no reuse licence in the publisher PDF (p. 1073); no alternate reuse grant established.
