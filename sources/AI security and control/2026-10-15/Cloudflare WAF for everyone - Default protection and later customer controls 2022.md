---
type: source
kind: post
title: "WAF for everyone: protecting the web from high severity vulnerabilities"
author: ["Tremante, Michael"]
issued: 2022-03-15
publisher: "Cloudflare Blog"
link: "https://blog.cloudflare.com/waf-for-everyone/"
accessed: 2026-10-15
tier: 3
areas: ["AI security and control"]
topics: ["Emergency provider interventions and customer authorization"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# WAF for everyone: protecting the web from high severity vulnerabilities

**Provenance.** Read the provider's formalization of free WAF protection; found by tracing the December 2021 Log4j expansion.

**Who is behind it.** Cloudflare product author promoting a new free product tier. Primary evidence for announced defaults/features, without independent effectiveness or consent research.

## Facts
- Cloudflare says it had deployed Log4j mitigations for "all traffic, including FREE zones" (Why are we doing this?). As of 2022-03-15; original retrospective provider account, with no December all-zone completion timestamp. ^f1
- Free users were already protected but dashboard access would arrive "Over the coming months" (When are we doing this?). As of publication; original rollout statement. A future UI is not evidence those controls were available during the original emergency. ^f2
- New free zones received automatic deployment; customers could eventually disable the ruleset or override actions to "LOG" (The Free Cloudflare Managed Ruleset; Deploying and configuring). As of publication; original feature announcement. ^f3

## Views
- Tremante argues Cloudflare's reach creates a responsibility to provide baseline security, funded by efficient shared infrastructure. The safety/low-false-positive claims are qualitative product claims. ^v1
