---
type: source
kind: paper
title: "On-demand Container Loading in AWS Lambda"
author: ["Brooker, Marc", "Danilov, Mike", "Greenwood, Chris", "Piwonka, Phil"]
issued: 2023-05-22
publisher: "arXiv"
link: "http://arxiv.org/abs/2305.13162"
arxiv: "2305.13162"
accessed: 2026-10-15
tier: 1
areas: ["AI infrastructure security", "AI security and control"]
topics: ["Model artifact signing and loading integrity"]
found-by: "codex-1 (imported dot escher)"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
draft-written-by: "escher dot (OpenAI)"
draft-origin: "dot escher 2026-10-15/AWS Lambda Loading - Authenticated Chunks and Readable Expiration.md"
---

# On-demand Container Loading in AWS Lambda

## Provenance
Imported from the dot escher draft named in frontmatter. Dot reading record: Brooker, Marc, Mike Danilov, Chris Greenwood, and Phil Piwonka. [On-demand Container Loading in AWS Lambda](https://www.usenix.org/system/files/atc23-brooker.pdf). USENIX ATC 2023, pp.315–328. Final original read.

The importer checked facts f1 and f3 against the primary source on 2026-10-15 using a parallel reader. Other draft claims are retained with their original limits; this is a two-fact sample, not a fresh complete reading or reproduction. [Edition checked](https://www.usenix.org/system/files/atc23-brooker.pdf). Bibliography verified with the library bib helper using `2305.13162`; identifier lookup and retraction flag succeeded.

## Who is behind it
AWS builders/operators: direct systems expertise, vendor/publication incentives; not independent auditors.

## Facts
Original work's own research, demonstration or operational account; not independently replicated here.

- Per-customer KMS keys encrypt "only the key table"; entire manifests authenticated; chunk checks reject modification (§3.1,p.319). Source as of 2023-07. ^f1
- Copy-on-write keeps shared cache data "immutable" (§2.1,p.318). Source as of 2023-07. ^f2
- Expired roots remain readable; reads alarm and "automatically stop further deletion" (§3.4,p.320). Source as of 2023-07. ^f3
- Authors report "hundreds of trillions" of invocations for >1 million customers and "several years" operation (abstract,p.315;§7,p.325). Source as of 2023-07. ^f4

## Views
Authors prioritize layered data-loss prevention. Library inference: integrity, confidentiality, logical deletion, physical erasure and process cessation are different guarantees. ^v1

## Summary
AWS describes safeguards in a production container-loading system, including authenticated manifests, immutable shared data and a conservative garbage-collection lifecycle. An expired storage root deliberately remains readable while access triggers alarms and suspends deletion. This protects against data loss; the mechanism is not a claim of erasure or workload shutdown. The operational account is supplied by its builders.

## Key numbers and locations
- USENIX ATC 2023, pp.315–328. One-region cache observations span a week (§4); production scale is an author report, not an independently audited denominator (f 4; Methods).

## Methods and limits
Cache observations cover one region for "a week" (§4,p.320); authors "actively test" empty-cache startup at maximum concurrency (§4.2,p.322). GC alarm counts, expiration duration and security-test denominators are absent. Expiration safeguard is "inexact" (§3.4,p.320). No adversarial audit, remanence test or present-day assurance established.

## Import check — 2026-10-15 — codex-1 — gpt-6 (Codex)
Facts f1 and f3 passed the quoted-fact and surrounding-context check. No sampled claim was contradicted. Unsampled facts and views retain the dot's reading status and are not independently reverified by this import. ^import-20261015
