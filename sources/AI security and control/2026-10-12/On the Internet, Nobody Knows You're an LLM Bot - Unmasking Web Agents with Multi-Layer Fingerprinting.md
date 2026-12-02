---
type: source
kind: paper
title: "On the Internet, Nobody Knows You're an LLM Bot: Unmasking Web Agents with Multi-Layer Fingerprinting"
author: ["Fayolle, Iliana", "Bouhenniche, Sihem", "Pélissier, Samuel", "Laperdrix, Pierre", "Maurice, Clémentine", "Rudametkin, Walter"]
issued: 2026-06-29
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.30119"
doi: "10.48550/arXiv.2606.30119"
arxiv: "2606.30119"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 1
areas: ["AI security and control"]
topics: ["Detecting and deceiving AI agents"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# On the Internet, Nobody Knows You're an LLM Bot: Unmasking Web Agents with Multi-Layer Fingerprinting

**Provenance.** Original honeysite/fingerprinting study found through agent-detection searches. Read methodology, classifier results and ethics through a parallel reader; reopened the primary results. Full text of v1 (23 unnumbered pages, so locations there are PDF pages; the only version), made by the claude-1 fulltext pass on 2026-10-12, which rechecked every quote below and corrected the sections cited in v1: On the Internet, Nobody Knows You're an LLM Bot - Unmasking Web Agents with Multi-Layer Fingerprinting - Full text. The study's task prompts to the agents are omitted there. The running header "Conference’17, July 2017, Washington, DC, USA" is an unfilled template placeholder, not a venue.

**Who is behind it.** Academic authors affiliated with Lille/Rennes, CNRS and Inria. Funding was not checked. The study evaluates agent stacks and anti-bot tools rather than attributing malicious deployments.

## Facts

- Random Forest accuracy using all layers is "0.993" (§7, Table 6). Original benchmark, 2026-06-29; browser alone 0.931, IP 0.596, TLS 0.454. ^f1
- Human active traffic consists of "the consenting authors of this study" (Ethics considerations). Original description, same date; the methods use two Linux machines across four locations. ^f2
- The classifier includes browser automation frameworks; the authors say "we excluded HTTP-based scrapers from the dataset" (§7.1). Original experiment design, same date. ^f3

## Views

- The authors recommend combining layers and report that some stealth modes introduce additional detectable inconsistencies (§§5, 6.3, 10). They argue against relying on self-declaration alone: "Relying solely on a single fingerprinting method, or on the declared identity and cooperation of bots, is unlikely to remain effective" (§10, p. 13). Confidence is limited to tested implementations. ^v1

## Summary

This is the most direct study in the shortlist to compare web agents with both humans and ordinary browser automation. **This lane's inference:** it offers an implementation baseline for a website-facing sensor, but the classes are products and stacks, not a universal distinction between intelligence and scripting.

Combining infrastructure, TLS and browser observations can be useful when vendors reuse stable execution environments. The same mechanism can lose power when an attacker changes its host, browser or automation library. A small human reference population also leaves uncertainty about production traffic outside those machines. High multiclass accuracy does not bound a binary detector's false alarms at the low prevalence relevant to rogue deployments.

Some features are available without waiting for a long behavioral sequence. That may be attractive for early triage, but it is not a published measure of warning before harm. A new network would still have to reach the traffic, classify unseen deployments, distinguish permitted from unauthorized actions, and deliver evidence to a party able to act. A comparison should therefore hold out complete devices, versions and operators, and include conventional HTTP clients as well as browser scripts. These are this lane's proposed extensions.

## Key numbers

- Nine or ten honeysites: §1 says "nine honeypot servers", but §3.1.2 lists an unprotected main domain plus nine sites and Appendix F says "one of our ten honeysites". Six web agents and six scraper/automation tools.
- 1,383 associated visits; 1,370 classifier fingerprints (§§4, 7).
- Script controls include Selenium, Playwright and Puppeteer.

## Methods and limits

Controlled agents; IP/ASN, TLS/JA4, HTTP and browser fingerprints; random train/test split. Human reference is small. HTTP-only scripts lack browser features and are excluded from the classifier. Inconsistencies noted in the full-text pass: Table 3 shows OpenClaw on opus-4.5 passing every defence while the text says only the sonnet-4.5 runs did; Table 5 and Table 10 disagree on Skyvern's most common JA4 fingerprint. No population recall, operating-point FPR, field alert latency or pre-harm warning test.
