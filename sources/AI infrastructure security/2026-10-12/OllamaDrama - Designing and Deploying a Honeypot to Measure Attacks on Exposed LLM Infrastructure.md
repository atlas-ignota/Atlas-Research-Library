---
type: source
kind: paper
title: "OllamaDrama: Designing and Deploying a Honeypot to Measure Attacks on Exposed LLM Infrastructure"
author: ["Elzer, Karina", "Johansen, Niklas Netterstrøm", "Vasilomanolakis, Emmanouil"]
issued: 2026-09-24
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.29757"
arxiv: "2609.29757"
accessed: 2026-10-12
license: "arXiv.org perpetual non-exclusive license"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Stolen compute and exposed AI inference servers"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# OllamaDrama: Designing and Deploying a Honeypot to Measure Attacks on Exposed LLM Infrastructure

**Provenance.** Original honeypot study; read architecture, deployment, endpoint statistics and outcome limits. Captured instructions aimed at AI readers are omitted. Read arXiv v1. Full text: OllamaDrama - Designing and Deploying a Honeypot to Measure Attacks on Exposed LLM Infrastructure - Full text.

**Who is behind it.** Technical University of Denmark researchers; no commercial funding statement found in the sections read. Academic measurement.

## Facts

- Four honeypots logged 290,887 interactions from 2,793 source IPs across 84 days (Abstract; section 4.1). June 29–September 20, 2026; original telemetry "without a backing LLM or execution engine" (section 3). ^f1
- Model/service information requests accounted for "79.36%" (section 4.3). Same period; original traffic categorization. ^f2
- Researchers recorded "3,983 attempts to execute model modifications" (section 4.3). Same period; original requests, not successful installed models. ^f3

## Views

- Authors assess the traffic as spanning reconnaissance and specific attack attempts (section 4.4). Behavioral attribution, without an Internet-wide success estimate. ^v1

## Summary

Ollure emulates API responses and state without actually running models or executing submitted workloads. Requests include inference checks, model manipulation and exploitation attempts. General scanner traffic cannot automatically be called malicious.

**Library interpretation.** The architecture is essential to understanding these counts: they measure demand and attempts, not stolen computation. A client may keep submitting requests to a realistic emulator without obtaining useful reasoning. Tool schemas, requested model downloads or claimed exploit activity consequently do not prove completed code execution or resource acquisition. This source should inform attacker behavior and discovery tests, not the inventory of successful deployments.

The study also gives a useful counterweight to vendor reports of agent-backed offensive use: this particular configuration recorded no downstream third-party attack proxying, and its design limited what could succeed. Absence of such events does not establish absence elsewhere. Useful outcome measurements would distinguish incoming queries, correct model answers, enacted client actions and actual resources retained after response. Without that progression, raw traffic volume can make a small or wholly emulated surface appear like a large compute market.

## Key numbers

- Deployment counts/time window (^f1); administrative attempts (^f3), not successful theft.

## Methods and limits

Four low/medium-interaction sensors; no real inference. Some traffic is legitimate research scanning. Source IPs are not unique attackers.
