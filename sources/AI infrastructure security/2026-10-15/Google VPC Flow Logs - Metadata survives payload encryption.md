---
type: "source"
kind: "webpage"
title: "VPC Flow Logs"
author: ["Google Cloud"]
publisher: "Google Cloud Documentation"
link: "https://docs.cloud.google.com/vpc/docs/flow-logs"
accessed: "2026-10-15"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# VPC Flow Logs

**Provenance.** Official overview; read scope, collection and sampling sections in English.

**Who is behind it.** Google specifies a customer-visible logging facility, not every internal abuse-monitoring capability.

## Facts
- VPC Flow Logs samples packets and aggregates by "IP connection (5-tuple)" (opening). As of 2026-10-15; original behavior. ^f1
- Sampling happens on the "physical host"; the primary rate varies with load and is not customer-configurable (Log sampling and processing). Same date; original observation location. ^f2
- The service "doesn't capture every packet"; byte/packet totals are estimates, and 100% secondary sampling retains primary-generated records only (same section). Same date; original completeness limit. ^f3

## Views
- Library inference: encrypted confidential-VM traffic can leave observable endpoints, timing and volumes outside the TEE, provided it traverses the provider network. Flow logging is not plaintext inspection or a guarantee of complete packet retention. ^v1
