---
type: source
kind: paper
title: "A Simple Solution to Improving Human Supervision of Algorithms: Evidence from Smart Vending"
author: ["Zhao, Minda", "Han, Brian Rongqing", "Chen, Xin", "Zhu, Tao"]
issued: 2026-07-01
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.00420"
arxiv: "2607.00420"
tier: 2
bib: verified
retracted: false
accessed: 2026-10-14
areas: ["AI security and control"]
topics: ["Institutional design for meaningful human oversight"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
status: unreviewed
standing: noncanonical
---

# A Simple Solution to Improving Human Supervision — Smart Vending

**Provenance.** Read primary HTML's design, Table 1 and interpretation; found via oversight searches. Bib verified.

**Who is behind it.** Operations researchers collaborating with Fengyi Technology. Single-company operational study; funding not established in the passages read.

## Facts

- The "46-day experiment" began 2023-05-04: 553 workers, randomized to no/free/constrained downward overrides (§3.3). Original field experiment, reported 2026-07-01. ^f1
- Constrained workers could reduce "at most two SKUs per machine"; all arms retained upward discretion and rare operational exceptions (§1; §3.3). Original implemented policy, same date. ^f2
- Authors report inventory falling "1.28%" with constrained override, without significant sales change; free override reduced inventory 1.95% and sales 1.19% (Table 1, §4). Original results, same date. ^f3

## Views

- Authors attribute benefits to prioritizing stronger private-information signals. Mechanism interpretation, rather than direct measurement of judgment quality. ^v1

## Summary

An enforced and visible override rule changed operational outcomes; unrestricted intervention also incurred costs. This supports testing the structure of decision rights rather than counting overrides. [Primary text](https://arxiv.org/html/2607.00420v1).

## Key numbers

553 workers; cap two; inventory −1.28% as interpreted by authors (^f1–f3).

## Methods and limits

Worker-randomized, rerandomized for balance; difference-in-differences with clustered errors. Percentages summarize log(quantity+1) coefficients. Nonsignificant sales change is not equivalence; no LLM safety or escalation test.
