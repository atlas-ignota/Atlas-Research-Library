---
type: source
kind: report
title: "Access issues affecting OpenAI websites"
author: ["OpenAI"]
issued: 2025-11-18
publisher: "OpenAI Status"
link: "https://status.openai.com/incidents/01KABE2437NJYKBFHT22SD3H92/write-up"
accessed: 2026-10-16
tier: 3
areas: ["Cyber and infrastructure resilience"]
topics: ["Model and API withdrawal, migration and service continuity"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Access issues affecting OpenAI websites

**Provenance.** Entire original provider write-up read in valid fetch-source text. Incident date shown; write-up publication date unstated. [Incident history](https://status.openai.com/incidents/01KABE2437NJYKBFHT22SD3H92) is another presentation of the same work.

**Who is behind it.** OpenAI reports its own product boundary and an unnamed networking supplier's fault. It does not independently audit that supplier.

## Facts
- "ChatGPT Web", platform.openai.com, Sora.com and openai.com returned 403/504 errors approximately 03:30–06:40 PST November 18; ChatGPT/Sora mobile apps remained unaffected (opening). As of 2025-11-18; original provider report. ^f1
- "API traffic and backend services remained healthy and unaffected." (opening). As of 2025-11-18; original, an explicit limit on claims of general AI API failure. ^f2
- OpenAI attributes the failure to a "faulty configuration rollout" at an upstream networking provider, rolled back at 06:40 PST (cause paragraph). As of 2025-11-18; original attribution; Cloudflare is not named. ^f3

## Views
- OpenAI plans authentication resilience improvements; no measured customer failover is reported. ^v1
