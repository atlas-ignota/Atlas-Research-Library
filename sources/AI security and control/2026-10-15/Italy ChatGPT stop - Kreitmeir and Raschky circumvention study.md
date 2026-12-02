---
type: "source"
kind: "paper"
title: "The Unintended Consequences of Censoring Digital Technology -- Evidence from Italy's ChatGPT Ban"
author: ["Kreitmeir, David H.","Raschky, Paul A."]
issued: "2023-04-18"
publisher: "arXiv"
link: "https://arxiv.org/abs/2304.09339"
arxiv: "2304.09339"
accessed: "2026-10-15"
tier: 1
areas: ["AI security and control"]
topics: ["Model and API withdrawal, migration and service continuity"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# The Unintended Consequences of Censoring Digital Technology -- Evidence from Italy's ChatGPT Ban

**Provenance.** arXiv v1 downloaded and read, emphasizing data/methods and adaptation results. Bibliography verified with the prescribed helper. The PDF cover says 20 April while arXiv records submission on 18 April; issued follows verified metadata. SSRN 4422548 and SoDa Labs Working Paper 2023-01 are versions of this work, not independent replications.

**Who is behind it.** David Kreitmeir and Paul Raschky, Monash economics/SoDa Labs affiliations in the byline; an early working paper. Authors frame the privacy intervention as digital censorship and emphasize productivity costs. No funding declaration was found in inspected front matter; no claim of peer review.

## Facts

- The study uses GitHub activity from "over 8,000" users, with Italy treated and France/Austria controls for developer-output analyses (abstract; section 3). As of April 2023 data; original study, not a representative population of ChatGPT users. ^f1
- Its normalized Google Trends outcome rose by an estimated 52.2 percentage points on 3 April and averaged 20.6 points higher over the first workweek. "share of queries on VPNs" (section 5, printed p. 10). As of first week April 2023; original synthetic-control estimates. These are normalized query-index differences, not percentages of Italians installing VPNs. ^f2
- It reports a positive Tor-bridge effect averaging "about 9.4 percentage points" (section 5, p. 11), although the modeled outcome is log user count; the figure caption says "log number" (p. 11). As of first week April 2023; original result with a unit-label ambiguity. Do not convert this into a share of ChatGPT users. ^f3
- The developer-output headline is "around 50%" lower over the first two business days, with later estimated effects not significant (abstract; section 4, Tables 1–2). As of 2023-04-03/04 and later study days; original observational estimate, not direct measurement of restored ChatGPT access. ^f4

## Views

- Kreitmeir and Raschky interpret the short-lived output decline plus circumvention proxies as users adapting successfully. They acknowledge search results can represent stated preferences (p. 10). Actual ChatGPT sessions, proxy use and individual mediation were not observed. ^v1

## Summary

The study supplies evidence of adaptation activity after a territorial service stop, with useful limits. It combines a difference-in-differences analysis of professional GitHub users with country-level generalized synthetic controls for VPN searches and Tor use. The circumvention analysis uses cross-country data and an interactive fixed-effects model with parametric-bootstrap inference. VPN interest spikes on the first working day then recedes; Tor bridge use remains elevated during the first workweek.

These outcomes are not a denominator-based access audit. Google Trends normalization complicates the paper's percentage-point language. Tor users may use that network for many reasons, and the paper's log-count model differs from its verbal unit label. The data do not identify which people used the new routes, what share reached ChatGPT, whether model access occurred through the API or an alternative provider, or whether a particular legal restriction remained effective for other people.

The GitHub output recovery likewise does not establish access restoration: it could reflect alternative tools, changed work patterns or other adaptation. It provides supporting context for the authors' interpretation. This is early observational work with a short post-period, a single treated country and a selected coding population.

The strongest defensible finding is that a provider's territorial service disablement coincided with measurable increases in circumvention-related activity. It does not demonstrate either total failure or total success of the stop. Combine it with [[Unpopular policies and ChatGPT Italy - ECIS 2024 evidence]] and the contemporaneous PizzaGPT creator record; keep all three evidence types separate.

## Key numbers

- More than 8,000 selected GitHub users; Italy versus France/Austria for output (abstract/section 3).
- VPN outcome +52.2 normalized-index percentage points on 3 April; +20.6 average workweek (p. 10).
- Tor bridges: paper's 9.4 label, derived from log-count outcome (p. 11).
- About 50% short-run output headline (abstract; Tables 1–2).

## Methods and limits

DiD plus generalized synthetic controls; no randomized stop, matched individual access histories, representative VPN downloads or all-host traffic measurement. Full text preserves page markers and source wording, including inconsistent calendar/date and unit labels rather than correcting them silently.
