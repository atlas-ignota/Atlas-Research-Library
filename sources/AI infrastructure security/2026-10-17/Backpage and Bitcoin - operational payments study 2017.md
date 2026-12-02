---
type: "source"
kind: "paper"
title: "Backpage and Bitcoin"
author: ["Portnoff, Rebecca S.","Huang, Danny Yuxing","Doerfler, Periwinkle","Afroz, Sadia","McCoy, Damon"]
issued: "2017-08-13"
publisher: "Proceedings of the 23rd ACM SIGKDD International Conference on Knowledge Discovery and Data Mining"
link: "http://dx.doi.org/10.1145/3097983.3098082"
doi: "10.1145/3097983.3098082"
accessed: "2026-10-17"
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Financial service restrictions and cryptocurrency recovery"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Backpage and Bitcoin

**Provenance.** Read selected dataset/payment sections in [author-hosted PDF](https://www.sysnet.ucsd.edu/sysnet/miscpapers/backcoin-kdd17.pdf). Required bib verified matching DOI/title; PDF adds subtitle Uncovering Human Traffickers.

**Who is behind it.** Academic security/measurement researchers; study aims to link advertisements and payments, not estimate cutoff effects.

## Facts

- Section 3.2 says "GoCoin processes all bitcoin payments on Backpage" and lists "bitcoin or a hand mailed check" for adult-ad payment. Original observed checkout mechanics, 2016–2017 study period. ^f1
- Authors scraped from "December 11, 2016" to "January 9, 2017" and directly studied purchasing/HTML (§§3.1–4). This establishes a working later alternative, not first deployment after 2015. Original measurement. ^f2
- Copyright notice requires permission for republication including "to post on servers" (p. 1). No library full text made. ^f3

## Views

- Authors argue ad pricing/timing can link payments to ad groups; attribution accuracy is separate from financial resilience. ^v1

## Summary

Shows continuing dependence on a Bitcoin intermediary, fresh invoice addresses and preloaded credits. A move to cryptocurrency did not remove all service providers.

## Key numbers

- Observed scrape dates above; no measured revenue recovery.

## Methods and limits

- Targeted sections only; 2015 causal transition not directly measured.
