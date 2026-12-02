---
type: "source"
kind: "paper"
title: "Nysiad: Practical Protocol Transformation to Tolerate Byzantine Failures"
author: ["Ho, Chi","van Renesse, Robbert","Bickford, Mark","Dolev, Danny"]
issued: 2008
publisher: "USENIX Association"
link: "https://www.usenix.org/legacy/events/nsdi08/tech/ho.html"
original: "https://www.usenix.org/legacy/events/nsdi08/tech/full_papers/ho/ho_html/index.html"
venue: "5th USENIX Symposium on Networked Systems Design and Implementation"
accessed: 2026-10-16
tier: 2
areas: ["AI infrastructure security"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# Nysiad: Practical Protocol Transformation to Tolerate Byzantine Failures

## Provenance
Original paper imported from Escher's 2026-10-16 draft. The importer independently checked the two factual passages below and the available bibliographic metadata against the original; other analysis is adapted from the draft. Selected passages were reread, not a full independent replication. Read edition: https://www.usenix.org/legacy/events/nsdi08/tech/full_papers/ho/ho_html/index.html.

## Who is behind it
Cornell/ATC-NY/Hebrew University authors; government/Intel funding; designers’ self-evaluation.

## Facts

- Credit scheme prevents ignoring input messages seen by correct monitors while ordering others; it is conditional on observed inputs. Exact wording: "that correct monitors observe" (§ 4.3 credits). As of 2008 paper; Original source’s study, design or operational account; not independently replicated. ^f1
- Guard must remember that epoch terminated to prevent replay after cleaning a replica. Exact wording: "has terminated" (§ 4.4). As of 2008 paper; Original source’s study, design or operational account; not independently replicated. ^f2

## Views

- Authors suggest mission-critical practicality (§ 1); overhead simulation does not establish deployed fault assurance. No numerical confidence in these recommendations was established by this import. ^v1

## Summary
Nysiad transforms a distributed protocol using guards and monitors intended to constrain Byzantine behavior. The input-ordering mechanism depends on messages observed by correct monitors, and changes in guard epochs require retained information to prevent replay. Those conditions define a narrower claim than an externally complete or universally truthful event record. The performance study uses a modeled environment with simplified communication and cryptographic costs. It does not establish deployed resistance to common-mode bugs, partitions, denial of service or persistent-state loss. The trust placed in guard diversity, authentication and supporting infrastructure therefore remains material. The import checks selected official text and records the publication year without turning HTML-generation or website-update dates into a publication date.

## Key numbers

- No guard-count inequality or table-derived performance number is adopted in this import. The checked claims concern observed-input coverage and remembering terminated epochs (§§ 4.3–4.4).

## Methods and limits
Assumes guard diversity, authentication and trusted Olympus. Common-mode deterministic bugs, link DoS, partitions and high churn remain limitations (§ 7). No durable crash-recovery benchmark identified. Import limitation: unverified table/figure-derived adjuncts from the draft are omitted; the two retained Facts are supported by original prose.
