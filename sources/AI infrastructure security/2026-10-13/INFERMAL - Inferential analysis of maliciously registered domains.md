---
type: "source"
kind: "paper"
title: "INFERMAL: Inferential analysis of maliciously registered domains"
author: ["Nosyk, Yevheniya","Korczyński, Maciej","Gañán, Carlos","Maroofi, Sourena","Bayer, Jan","Odgerel, Zul","Tajalizadehkhoob, Samaneh","Duda, Andrzej"]
issued: "2025-12-01"
publisher: "arXiv"
link: "https://arxiv.org/abs/2512.01391"
doi: "10.48550/arXiv.2512.01391"
arxiv: "2512.01391"
accessed: 2026-10-15
license: "arXiv.org perpetual non-exclusive license"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Abuse reporting and provider response","Malicious-site takedown latency and service coverage"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# INFERMAL: Inferential analysis of maliciously registered domains

**Provenance.** Read the [2024 ICANN report](https://www.icann.org/en/system/files/files/inferential-analysis-maliciously-registered-domains-08nov24-en.pdf), then arXiv v1 bibliography and §§4.2/5.3/6.6 to verify the same notification findings. [Another ICANN-hosted version](https://www.icann.org/en/system/files/files/infermal-inferential-analysis-of-maliciously-registered-domains-13nov24-en.pdf) was discovered but not read. Codex cannot run bib; identifiers remain pending.

**Who is behind it.** KOR Labs/Grenoble Alpes researchers, with ICANN project coordination. The cover distinguishes research authors and ICANN coordinators; arXiv metadata lists eight authors. Commissioned sector research, not an independent audit of every registrar.

## Facts

- Investigators notified 22 registrars about 768 phishing domains: "768 phishing domains" (§6.6; ICANN p.10). Original August 2023–January 2024 dataset. ^f1
- Mean blocklist-to-DNS-mitigation uptime was 70 minutes notified versus 61 unreported: "an average of 70 minutes" (§6.6). Same original dataset. ^f2
- Inclusion requires successful DNS mitigation: "only domains that were mitigated at the DNS level" (§4.2; p.5), within one month. Same original selection rule. ^f3

## Views

- Authors hypothesize feed subscriptions or concurrent reporting explain the weak difference (§6.6); causal explanation is untested. ^v1

## Summary

Reports went through NetBeacon during the initial measurement, and DNS responses/registration holds established the endpoint. The study found little reported-versus-unreported difference.

Successful mitigation is part of being admitted to the analysis, so this sample cannot establish the outcome for the nonresponding population. The notification comparison is useful evidence against assuming incremental benefit from another reporting channel; it is not evidence that every provider stops every reported domain in roughly an hour. No random assignment or notifier-specific standing contract is demonstrated in the sections read.

## Key numbers

- 768 notifications; 70 versus 61 minutes: ^f1–^f2.

## Methods and limits

Research dataset, selected for recent registration and observed DNS takedown. Blocklist clock, other reporters and survivorship limit causal and tail interpretations. Broader registration-price regressions were inspected but are outside this note's timing focus.

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2512.01391) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

## Full-text upkeep — 2026-10-14

Complete arXiv v1 PDF (20 pages) retrieved; arXiv nonexclusive distribution license, no reusable alternative established.

Checked route: [https://arxiv.org/pdf/2512.01391](https://arxiv.org/pdf/2512.01391). The library does not contain a new complete reproduction from this pass.
