---
type: source
kind: post
title: "From Phishing to LLMjacking: Threat Actors Targeting Cloud Billing Accounts for LLM Usage"
author: ["Ayal, Shira","Maccarone, Andre"]
issued: 2026-10-20
publisher: "Wiz"
link: "https://www.wiz.io/blog/from-phishing-to-llmjacking"
accessed: 2026-10-21
tier: 3
areas: ["AI infrastructure security"]
topics: ["Stolen compute and exposed AI inference servers"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# From Phishing to LLMjacking: Threat Actors Targeting Cloud Billing Accounts for LLM Usage

## Provenance
Wiz CIRT investigation account, imported from the October 21 Escher dot draft. Read the original article prose through its detection guidance and checked both quoted facts. Byline and displayed publication date match the draft; no DOI or arXiv identifier is stated.

## Who is behind it
Cloud-security vendor incident responders. Product promotion accompanies the findings; underlying customer logs and commercial investigation arrangements were not inspected.

## Facts
- Wiz says external attacker-controlled projects charged victims' billing accounts while prompts and outputs "remained completely hidden" from those victims (introduction). As of October 20, 2026; original investigation claim about the observed cross-tenant visibility boundary. ^f1
- Wiz reports demoting existing administrators to "read-only billing viewers", preventing them from directly revoking permissions or detaching rogue projects in the console (Defence Evasion: Geographic Blending and Admin Lockout). As of October 20, 2026; original investigation claim. ^f2

## Views
- Wiz recommends correlating identity, administrative and billing logs to detect the abuse (Detection and Threat Hunting Indicators). No measured detection performance accompanies that advice. ^v1

## Reading limits
Public prose read; customer-only queries, underlying logs and images uninspected. No verified workload-cessation endpoint or independently attributed autonomous model is established.
