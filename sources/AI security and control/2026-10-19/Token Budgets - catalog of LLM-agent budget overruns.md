---
type: source
kind: paper
title: "Token Budgets: An Empirical Catalog of 63 LLM-Agent Budget-Overrun Incidents, with an Affine-Typed Rust Mitigation as a Case Study"
author: ["Khan, Sajjad"]
issued: 2026-06-02
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.04056"
arxiv: "2606.04056"
accessed: 2026-10-19
tier: 2
areas: ["AI security and control"]
topics: ["Agent execution budgets and costs"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Token Budgets: An Empirical Catalog of 63 LLM-Agent Budget-Overrun Incidents, with an Affine-Typed Rust Mitigation as a Case Study

**Provenance.** arXiv v1; bib verified its title, author and date. Read abstract, scope, catalog methods/composition, enforcement taxonomy and limits. The linked main artifact repository and catalog CSV both returned 404.

**Who is behind it.** Single-author preprint proposing its own Rust mitigation; no peer-review status or funding was established.

## Facts

- The paper describes a "convenience sample" of English-language GitHub failures from 21 sub-projects (§II-A). As of 2026-06-02; original review, not representative prevalence evidence. ^f1
- Its 110 retained rows are grouped as 63 "Confirmed production failures" plus gaps, requests and borderline cases (§II-D). Original author classification, not independently reproduced. ^f2
- The paper warns that "110 distinct paying-customer overrun incidents" is not what the corpus represents (§II-D). Original scope qualification. ^f3

## Views

- Khan recommends provider caps plus granular local reservation/accounting. His Rust claim concerns bookkeeping integrity; the dollar guarantee depends on estimation and provider reporting. ^v1

## Summary

This is a lead collection for retry loops, fan-out, context growth and missing budget primitives. The paper separates runtime cost arithmetic from compile-time misuse resistance. Its editorial grouping cannot be recovered from one artifact column; the artifact was unavailable here.

## Methods and limits

No incident prevalence estimate, cloud billing-lag measurement or replicated production-cap test.
