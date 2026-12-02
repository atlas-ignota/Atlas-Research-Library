---
type: "source"
kind: "article"
title: "Deleting data distributed throughout your microservices architecture"
author: ["Twitter Engineering"]
issued: 2020-05-04
publisher: "Twitter Engineering"
link: "https://blog.x.com/engineering/en_us/topics/infrastructure/2020/deleting-data-distributed-throughout-your-microservices-architecture"
original: "https://blog.x.com/engineering/en_us/topics/infrastructure/2020/deleting-data-distributed-throughout-your-microservices-architecture"
edition: "Original engineering blog article, May 4, 2020; accessible page has no personal byline"
accessed: 2026-10-16
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Secure deletion, key retirement and recovery tests"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# Deleting data distributed throughout your microservices architecture

## Provenance
Original article imported from Escher's 2026-10-16 draft. The importer independently checked the two factual passages below and the available bibliographic metadata against the original; other analysis is adapted from the draft. Selected passages were reread, not a full independent replication. Read edition: https://blog.x.com/engineering/en_us/topics/infrastructure/2020/deleting-data-distributed-throughout-your-microservices-architecture.

## Who is behind it
Twitter's engineering team describes its own erasure workflow; operational expertise, provider perspective, no independent evaluation.

## Facts

- Offline datasets including training data need separate processing; discovery depends on organizational knowledge and peers. Exact wording: "model training data" (Data Access and Processing Methods, paragraph beginning Finally). As of 2020-05-04 article; Original source’s study, design or operational account; not independently replicated. ^f1
- Partner-team asynchronous consumers call back to confirm deletion; the pipeline persists progress. Exact wording: "call back" (Data Access and Processing Methods, paragraph beginning You’ll need). As of 2020-05-04 article; Original source’s study, design or operational account; not independently replicated. ^f2

## Views

- Deletion should be a process rather than an event. Weight: an operational coordination pattern, not measured eradication performance (introduction). No numerical confidence in these recommendations was established by this import. ^v1

## Summary
Twitter's engineering account describes deletion as a coordinated process spanning service owners, online consumers and offline data-processing systems. Discovery depends on organizational knowledge as well as technical interfaces. Asynchronous consumers report completion, while stored progress, retries and alerts help track work that outlives the original deletion event. The account is especially useful for its treatment of broken events and copies such as training data that need separate handling. These are design and operating practices, rather than a measured distribution of successful erasure times. Cooperative callbacks can support workflow tracking without independently proving that all copies were found or removed. No hostile-operator test or exhaustive deletion-completeness audit is supplied by the described system.

## Key numbers

- No completion-rate or latency-distribution denominator is reported in the inspected engineering account; the relevant scope is asynchronous consumers plus separately processed offline data (Data Access and Processing Methods).

## Methods and limits
No completion rate, latency distribution or hostile-operator test is reported. Callback success and cooperative dataset discovery do not independently establish absence of latent copies.
