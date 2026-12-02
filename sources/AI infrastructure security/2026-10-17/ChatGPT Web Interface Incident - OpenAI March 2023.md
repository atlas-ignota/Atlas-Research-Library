---
type: "source"
kind: "webpage"
title: "ChatGPT Web Interface Incident"
author: ["OpenAI"]
issued: "2023-03-20"
publisher: "OpenAI Status"
link: "https://status.openai.com/incidents/jq9232rcmktd"
accessed: "2026-10-17"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Datacentre outages and downstream service restoration"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# ChatGPT Web Interface Incident

**Provenance.** Original public incident feed, read via helper text and its HTML update records. Embedded `published_at` fields establish UTC; rendered display alone omitted a timezone. Old incident URL now represents ID 01JMYB7405F905CH9TAQNNH1SP. No DOI/arXiv.

**Who is behind it.** Operator-maintained availability record, retrieved October 17, 2026; historical presentation has been migrated. It is not a forensic report.

## Facts

- Public investigation began March 20, 2023 at 16:41:47 UTC: “We are investigating an issue” (first update). This bounds public outage notice, not initial security discovery. Original historical record. ^f1
- At 20:12:34 UTC, “gradually rolling out a fix”; at 21:14:22 UTC, “Service is restored” while history remained unavailable (separate Monitoring updates). Original March 20 operational claims. ^f2
- March 21 at 02:54:22 UTC: “fully restored ChatGPT service” while past history restoration continued (Resolved). This closes the service incident, not history recovery or every security remediation. ^f3

## Views

- No separate causal security assessment. The March 24 [[March 20 ChatGPT outage - OpenAI disclosure 2023]] supplies the bug and payment-exposure account. ^v1
