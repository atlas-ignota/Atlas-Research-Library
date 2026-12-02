---
type: "source"
kind: "post"
title: "Redesigning Workers KV for increased availability and faster performance"
author: ["Robinson, Alex","Trautmann, Tyson"]
issued: 2025-08-08
publisher: "Cloudflare Blog"
link: "https://blog.cloudflare.com/rearchitecting-workers-kv-for-redundancy/"
accessed: 2026-10-27
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Cloud control-plane failures and recovery validation"]
found-by: "escher dot; codex-1 importer"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Redesigning Workers KV for increased availability and faster performance

## Provenance
Imported the Escher draft; original operator blog's rollout, read-your-own-write repair and latency descriptions checked. Linked outage postmortem and charts were not independently inspected.

## Who is behind it
Cloudflare engineers Alex Robinson and Tyson Trautmann describe their own production service. The operator has first-hand architectural knowledge and an incentive to present the redesign favorably; no independent benchmark or restoration exercise is supplied.

## Facts

- After copying data into its own backend, Cloudflare says manual failover of all operations was possible "within minutes" (Deploying the Solution). Original operator capability statement, 2025-08-08; not a measured restoration interval. ^f1

- Rapid read/write tests across a few keys and locations exposed a consistency regression; rollback and cache changes "restored the RYOW behavior" (Deploying the Solution). Original operator account, 2025-08-08. ^f2

- The service reports KVSP read p99 internal latency "below 5 milliseconds", compared with about 200 ms p99 for uncached third-party reads, normalized for transit to the nearest region (Results: Performance and Availability Gains). Original operator comparison, 2025-08-08; request denominator and measurement window not supplied in the checked prose. ^f3

## Views

- Cloudflare presents its own storage, active-active racing and reconciliation as resilience improvements, while complete removal of the third-party dependency remains future work (What's next). The report is not an independent availability guarantee. ^v1

## Summary
Cloudflare describes rebuilding Workers KV around its own storage while retaining another backend, racing requests and reconciling discrepancies. It reports first making an additional data copy and establishing manual failover capability, then rolling out active-active operation. The rollout itself exposed a read-your-own-write regression under rapid, adversarial reads and writes across a small key set. Rollback and cache population/invalidation changes addressed that behaviour according to the operator. The case provides concrete evidence that redundancy and backend diversity still require consistency tests and careful cache semantics. Its latency comparison concerns internal, transit-normalized paths and uncached external reads; it should not be restated as an unqualified end-user speedup. Similarly, a claimed ability to fail over within minutes is different from a measured outage-recovery distribution. The article gives useful production engineering detail but no independent replay, service-wide request denominator or quantified surviving-failure guarantee.

## Methods and reading limits
Complete prose read; charts, linked postmortem, load data and deployed implementation uninspected. Tier 2 reflects an informative operator case with unverified availability/performance endpoints.
