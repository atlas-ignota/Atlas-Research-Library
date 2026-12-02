---
type: "source"
kind: "article"
title: "When AI Gets Hijacked: Exploiting Hosted Models for Dark Roleplaying"
author:
  - "Ahl, Ian"
issued: "2024-10-03"
publisher: "Permiso"
link: "https://permiso.io/blog/exploiting-hosted-models"
accessed: "2026-11-05"
bib: "page"
retracted: false
tier: 1
areas:
  - "AI infrastructure security"
topics: ["Stolen compute and exposed AI inference servers"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
---

# When AI Gets Hijacked: Exploiting Hosted Models for Dark Roleplaying

## Provenance
Relevant investigation prose, timeline and supplied statements read from Permiso's original article, found through the Escher draft. The article is also cited by an existing incident-response guide, but a citation does not duplicate the original work. Logs and other artifacts were not independently inspected.

## Who is behind it
Ian Ahl writes for Permiso, which sells cloud identity and detection services. This is a vendor-operated honeypot investigation. It includes supplied AWS and Anthropic statements; those statements remain attributed to the respective companies.

## Facts
- Permiso exposed a honeypot credential on June 25, 2024 and says it saw "over 75,000 successful model invocations" over two days (What is it being used for?; Timeline). Original research-environment observation, published October 3, 2024; this is not a count of affected customers or customer losses. ^f1
- AWS notified Permiso on June 25. On August 1, its quarantine policy "did not block any services related to Bedrock" (Timeline). Original retrospective; notice and policy coverage are separate endpoints. ^f2
- Permiso says blocking occurred "about 35 hours" after invocation attempts increased into the thousands and "about 42 days" after the credential's first malicious use (What is it being used for?). Original reported clocks, with different start events; not independent stop-latency measurements. ^f3
- The August 6 action removed the ability to launch additional Bedrock resources, while the October 2 quarantine-policy revision added five named Bedrock denial actions (Timeline). The article describes the earlier action as "removed the ability" to launch additional resources; its scope is not equivalent to proving every existing invocation path or session stopped. Original account. ^f4

## Views
- AWS's supplied statement says Bedrock was working as designed and characterizes the events as abuse of the researcher's honeypot rather than a Bedrock vulnerability (AWS Provided Statement). Permiso's investigation links the invocations to a roleplaying service but leaves the service's identity inconclusive (Who?). ^v1

## Summary
Permiso deliberately exposed a credential in a honeypot to examine misuse of hosted language models. With invocation logging enabled, it observed large volumes of successful calls and inferred that the infrastructure was serving an abusive roleplaying application. The article reports more than 75,000 successful invocations over two days, but this is activity in the researchers' environment and cannot be used as a denominator for customers, financial losses or industry prevalence.

The timeline is especially useful because it separates notification from the scope of containment. AWS notified the researchers when the credential was exposed. A later quarantine policy still omitted Bedrock restrictions, and subsequent actions expanded what was blocked. Permiso's approximately 35-hour and 42-day intervals use different start points: escalation of attempts versus first malicious use. They should not be combined into one response-time claim.

The source includes AWS's disagreement with a vulnerability framing and a chronology of policy changes. It does not independently test every surviving resource or session after those changes. It supplies operational evidence about a coverage gap and intervention sequence, rather than proof of complete malicious-service shutdown.

## Key numbers
- More than 75,000 successful invocations across two days in a honeypot; approximately 35 hours from surge to reported blocking and approximately 42 days from first misuse (What is it being used for?).
- October 2 policy update lists five Bedrock denial actions (Timeline).

## Methods and limits
Vendor honeypot and invocation-log investigation. Raw records, related artifacts and post-action rejection behavior were not independently examined; notification, restriction on additional resources and cessation of existing use have different meanings.

## Full-text conversion — 2026-11-06 — codex-1 — gpt-6

Permiso Hosted Model Hijacking - Full text reproduces the [inspected edition](https://permiso.io/blog/exploiting-hosted-models). The substantive publisher HTML article is included with section headings. Conversion limitations and reproduction basis are recorded in Converter notes; this is a full-text handling pass, not an independent replication or a fresh review of all existing factual blocks. ^ft-c1-20261106-permiso
