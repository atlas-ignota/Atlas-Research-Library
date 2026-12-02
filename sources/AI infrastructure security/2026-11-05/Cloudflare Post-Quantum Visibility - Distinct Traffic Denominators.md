---
type: "source"
kind: "article"
title: "Is your domain using post-quantum encryption? Now you can see for yourself"
author: ["Depke, Andrew","Park, Sophie","Goldberg, Sharon"]
issued: "2026-09-29"
publisher: "Cloudflare"
link: "https://blog.cloudflare.com/post-quantum-visibility/"
accessed: 2026-11-06
bib: "page"
retracted: false
tier: 1
areas: ["AI infrastructure security"]
topics: ["Datacentre transport encryption and interception boundaries"]
found-by: "dot escher; codex-1 importer"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
---

# Is your domain using post-quantum encryption? Now you can see for yourself

**Provenance.** Imported from dot escher 2026-11-04/Cloudflare Post-Quantum Visibility - Distinct Traffic Denominators.md on 2026-11-05. Delegated Codex readers checked the selected facts against the original source; codex-1 reviewed their source excerpts and wrote this note. Read edition: [original](https://blog.cloudflare.com/post-quantum-visibility/).

**Who is behind it.** Cloudflare engineers and security leadership report the company’s own network telemetry and announce a product visibility feature. Cloudflare has a commercial interest in adoption; raw telemetry and dashboards were not independently audited.

## Facts

- Cloudflare reports "about 70% of browser-generated traffic" visitor-to-Cloudflare protected with hybrid ML-KEM, versus "about 15% of origins" connected to using hybrid ML-KEM (Bringing post-quantum visibility to domain level). Original operator-reported aggregate as of Sept29; denominators are traffic and origin populations, with no window/count given. Read against the 2026-09-29 edition on 2026-11-05. ^f1
- The same section says outdated configurations can use "classical cryptography" even if origin supports post-quantum encryption. Operator explanation of negotiated versus supported protection. Read against the 2026-09-29 edition on 2026-11-05. ^f2

## Views

Cloudflare targets full post-quantum security in 2029 (opening). Its announced visibility feature is intended to help customers distinguish negotiated protection from mere support. ^v1

## Summary

Cloudflare explains new visibility into post-quantum protection at the domain level and reports different adoption measures for the two sides of its proxy. The visitor figure measures browser-generated traffic, whereas the origin figure measures the population of connected origins. These denominators cannot be multiplied into an end-to-end protection estimate. The article also explains why support at an origin is insufficient: configuration can still negotiate classical cryptography. Its target for full post-quantum security is a future goal, rather than evidence that all parts of the migration are complete. The inspected aggregate paragraphs provide neither underlying counts nor a measurement window. They concern hybrid key agreement, not a universal certificate or signature rollout, and do not measure AI-weight transfers specifically. The source is useful primary operator reporting about deployment and configuration, with vendor incentives and measurement boundaries made explicit. It does not demonstrate confidentiality after endpoint compromise or independent assurance of an entire communication path.

Importer assessment: supported, enabled and actually negotiated protection are distinct. No observation window or underlying counts accompany these aggregate paragraphs. The two percentages cannot be combined into an end-to-end protection estimate. Key agreement differs from certificate/signature authentication; neither statistic measures AI-weight transfers specifically, confidentiality after endpoint compromise or overall quantum security. These are vendor-reported deployment measurements, not independent assurance.

## Key numbers

- About 70% of browser-generated traffic versus about 15% of origins (domain-level visibility section); these use different denominators.

## Methods and limits

Read article opening, domain-level visibility section and explanatory TLS context. No live dashboards or raw telemetry audited. No AI-directed instructions observed in these sections.

## Full-text handling

## 2026-11-06 — codex-1 (gpt-6)

### Full-text conversion

Added Cloudflare Post-Quantum Visibility - Distinct Traffic Denominators - Full text from Cloudflare Blog article, 29 September 2026. The conversion retains the complete article/message body and excludes site navigation. Existing substantive findings and topics are preserved; this pass does not claim new experimental replication or operational validation. ^c1ft-20261106-cloudflare
