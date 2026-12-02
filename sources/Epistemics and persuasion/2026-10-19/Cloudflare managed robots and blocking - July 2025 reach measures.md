---
type: "source"
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["Web content access and AI training-data licensing"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "post"
title: "Control content use for AI training with Cloudflare’s managed robots.txt and blocking for monetized content"
author: ["Lee, Jin-Hee","Gupta, Dipunj","Mitchell, Brian","Tatoris, Reid","Clausen, Henry"]
issued: "2025-07-01"
publisher: "Cloudflare Blog"
link: "https://blog.cloudflare.com/control-content-use-for-ai-training/"
tier: 2
---

# Control content use for AI training with Cloudflare’s managed robots.txt and blocking for monetized content

**Provenance.** Read the original product/method article, including reach data, managed declarations and ad-hostname enforcement.

**Who is behind it.** Cloudflare sells the infrastructure. Internal telemetry and product detection claims lack an independent benchmark here.

## Facts
- For robots, "compliance is voluntary and does not constitute access control" (Step 1: fully managed robots.txt, summarizing RFC 9309). Managed declarations are enabled by customers and prepended to existing files. Original product description, July 1, 2025. ^f1
- GPTBot site reach declines "from 35.46% to 28.97%" since the prior year's update despite increasing requests; Bytespider declines from over 40% to 9.37% (Giving ALL customers full control). Original telemetry. No endpoint sample sizes or stable-domain cohort disclosed. ^f2
- Top 10,000 Cloudflare domains: 37% have robots files; within found files 7.8% disallow GPTBot, 5.6% Google-Extended (Step 1). Quote: "only 37% of the top 10,000 domains". Original as-of-publication sample; conditional file percentages are not whole-web percentages. ^f3
- Separate enforcement blocks detected AI bots on hostnames detected serving ads (Step 2: block, but only where you show ads). No measured false-positive, evasion or availability rate. Original product design. ^f4

## Views
- Cloudflare associates reduced crawler reach with more blocking. No causal blocking evaluation is supplied. ^v1

## Summary
The source distinguishes managed preference statements, edge refusal and observed bot site reach. Requests can rise while reach falls. The reach comparison precedes the July launch, so cannot estimate its effect. It counts neither withdrawn pages nor human paywalls or archive holdings lost.

## Key numbers
- GPTBot reach 35.46% to 28.97%; Bytespider over 40% to 9.37% (f2).
- Popular-domain robots presence 37%, with conditional disallows (f3).

## Methods and limits
Cohort stability, classification and response-success definition are unclear. Customer-domain shares differ from corpus-token weights in [[Consent in Crisis - The Rapid Decline of the AI Data Commons]].
