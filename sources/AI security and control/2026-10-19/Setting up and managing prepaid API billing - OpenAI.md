---
type: source
kind: webpage
title: "Setting up and managing prepaid API billing"
author: ["OpenAI"]
publisher: "OpenAI Help Center"
link: "https://help.openai.com/en/articles/8264644-setting-up-and-managing-prepaid-api-billing"
accessed: 2026-10-19
tier: 3
areas: ["AI security and control"]
topics: ["Cloud budget controls and spending-stop latency"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Setting up and managing prepaid API billing

**Provenance.** Read the official page through web retrieval; fetch-source returned HTTP 403. Relative update text was not converted into an issue date.

**Who is behind it.** OpenAI's first-party billing guidance.

## Facts

- "API access may not stop immediately" when credits run out (Understand a negative balance). As of 2026-10-19; original caveat. Excess usage becomes negative credit deducted from the next purchase. ^f1
- Auto-reload is "turned on by default during setup" (Set up prepaid billing). As of access; original default. ^f2
- "A recharge limit is not an API usage limit" (Manage automatic recharges). As of access; original distinction; manual purchases are excluded. ^f3

## Views

- OpenAI warns against treating prepaid balance exhaustion as an instantaneous cutoff. ^v1
