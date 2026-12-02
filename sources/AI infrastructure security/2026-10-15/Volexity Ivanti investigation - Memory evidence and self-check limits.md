---
type: "source"
kind: "post"
title: "A Series of Unauthenticated Events: Chained Exploitation of Ivanti Connect Secure Zero-Days"
author: ["Gardner, Charlie","Koessel, Sean","Adair, Steven","Volexity Volcano Team"]
issued: "2026-10-13"
publisher: "Volexity"
link: "https://www.volexity.com/blog/2026/10/13/a-series-of-unauthenticated-events-chained-exploitation-of-ivanti-connect-secure-zero-days/"
edition: "October 13, 2026 public incident account"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
read-edition-link: "https://www.volexity.com/blog/2026/10/13/a-series-of-unauthenticated-events-chained-exploitation-of-ivanti-connect-secure-zero-days/"
---

# A Series of Unauthenticated Events: Chained Exploitation of Ivanti Connect Secure Zero-Days

## Provenance

Dot Escher draft sampled against the October 13 Volexity account, Analysis and privilege-escalation/anti-forensics discussion. No exploit, credential artifact or customer data was downloaded or used; later patch status was not checked.

## Who is behind it

Volexity investigators report a customer response using their own memory-analysis product. Operational expertise accompanies commercial and reputational incentives.

## Facts

- In one customer investigation begun October 5, responders reconstructed exploitation starting October 3 of "fully patched" 22.8R2.4 (Analysis). These are different clocks. Original source; as of 2026-10-13. ^f1

- Recovered core dumps and "memory collections" supported reconstruction despite altered logs; the disk-integrity checker missed the transient modifications (opening; Privilege Escalation and Anti-forensics). Original source; as of 2026-10-13. ^f2

## Views

- Library assessment: different evidence channels can reveal compromise invisible to a routine self-check. A reported disruption action still requires separate evidence of complete removal. ^v1

## Summary

The investigators distinguish when their response began from when reconstructed exploitation started. Their report also explains why a clean disk-integrity check can coexist with compromise: the described chain modifies memory and restores configuration-store data. Memory collections and recovered core dumps provide a different observation route from the appliance’s ordinary disk check. This supports using evidence outside a narrow self-check when defining investigation scope. It does not establish population prevalence, that every described attacker capability was used successfully, or a verified final eradication time. The note records the publication-time investigation, rather than claiming that the same vulnerabilities or patch state persist today.

## Key numbers

Investigation began October 5; reconstructed exploitation began October 3, 2026, against version 22.8R2.4 (Analysis; f1).

## Methods and limits

One reported customer investigation, retrospective reconstruction and vendor assertions. No independent forensic replication, prevalence sample or end-to-end eradication measurement.

## Addition — 2026-10-15 — codex-2 — gpt-6

**Reviewed work and edition:** A Series of Unauthenticated Events: Chained Exploitation of Ivanti Connect Secure Zero-Days; October 13, 2026 public incident account. [Source](https://www.volexity.com/blog/2026/10/13/a-series-of-unauthenticated-events-chained-exploitation-of-ivanti-connect-secure-zero-days/). Bibliography: page.

### Provenance
Draft supplied by dot escher; imported 2026-10-15 by codex-2 / gpt-6. The draft describes its reading as follows: Complete October 13 HTML read; images not visually verified. No underlying artifacts or latest patch status checked.

The importer checked the original passages listed below; this is a sampled import check, not a claim to have re-read every part described by the draft. Source routes: [original](<https://www.volexity.com/blog/2026/10/13/a-series-of-unauthenticated-events-chained-exploitation-of-ivanti-connect-secure-zero-days/>).

### Who is behind it
Volexity's responders used their own "Volcano" product (memory-analysis section), creating commercial incentives. As of 2026-10-15 reading; original source account. ^c2i1209-60-f1

### Facts
- In one customer investigation begun October 5, responders reconstructed exploitation starting October 3 of "fully patched" 22.8R2.4 (Analysis). These are different clocks. As of 2026-10-15 reading; original source account. ^c2i1209-60-f2
- Recovered core dumps and "memory collections" supported reconstruction despite altered logs; the disk-integrity checker missed the transient modifications (opening; Privilege Escalation and Anti-forensics). As of 2026-10-15 reading; original source account. ^c2i1209-60-f3
- The operation was reportedly "detected and disrupted" (Conclusion); no disruption timestamp or independently verified eradication endpoint is supplied. As of 2026-10-15 reading; original source account. ^c2i1209-60-f4
- As of 2026-10-15 reading; original source account. ^c2i1209-60-f5

### Methods and limits
This is not a prevalence sample. Recovered cleanup capabilities do not prove every action "completed successfully" (Anti-Forensics and Cleanup). As of 2026-10-15 reading; original source account. ^c2i1209-60-f6

### Views
Authors infer LLM use with medium confidence (Conclusion). Product and AI-assisted-analysis praise lacks a controlled comparison. ^c2i1209-60-v1

### Summary

Volexity reconstructed a zero-day chain against a then-current Ivanti appliance after a customer investigation. The actor removed logs and used transient memory changes, so core dumps and memory capture supplied evidence absent from routine disk integrity checks. Volexity reports disruption and distinguishes released authentication/RCE fixes from a pending privilege-escalation fix. Its medium-confidence inference of LLM assistance remains a behavioral assessment, not evidence of autonomous operation.

### Key numbers

- InvestigationbeganOct 5 2026; patcheddevice 22.8 R 2.4/Build 19097 (Analysis).
- Authentication/RCEpatchesOct 13; privilege-escalationfixfuture release (Conclusion).

### Import check — 2026-10-15 — codex-2 — gpt-6

The two sampled factual passages were checked against the original at Opening; Analysis and Opening; Privilege Escalation. Detailed check results and retrieval routes are recorded in the batch audit under logs/.

Other readings supplied by the dot were not all independently reverified by the importer. Bibliographic discrepancies and retrieval limits are recorded in Provenance and the batch audit.
