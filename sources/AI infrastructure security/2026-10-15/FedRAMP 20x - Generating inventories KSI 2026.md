---
type: source
kind: standard
title: "FedRAMP Consolidated Rules for 2026 — Policy and Inventory"
author: ["Federal Risk and Authorization Management Program"]
issued: 2026-06-24
publisher: "U.S. General Services Administration"
link: "https://www.fedramp.gov/2026/providers/20x/key-security-indicators/policy-and-inventory/"
accessed: 2026-10-15
tier: 3
areas: ["AI infrastructure security"]
topics: ["Auditing model-weight custody and retirement","Model-weight copies, hosting custody and inventory completeness"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# FedRAMP 20x: generating inventories

**Provenance.** Official consolidated-rules page, located by delegated research and read from helper-fetched text. Read KSI-PIY-GIV and its changelog/control mapping; adjacent governance indicators were skimmed. June 24 is the stated official launch date, not a claim about when a particular provider transitioned. October 13 adds CM-8(2)/(4) mappings.

**Who is behind it.** GSA's federal cloud assurance programme. This is a programme requirement, not a provider's published validation result. Mapping to a control does not demonstrate implementation of that control by a named service.

## Facts

- KSI-PIY-GIV states: "Authoritative sources are used to automatically generate real-time inventories of all information resources when needed." It maps to CM-12, CM-8 and enhancements, among other controls (Generating Inventories). As of October 15, 2026; original rule. ^f1

## Views

- Library inference: this provides a route to request machine-generated artifact evidence if weights and related artifacts are included as information resources. The read page supplies no AI-specific definition of a recoverable weight copy, no discovery-recall threshold and no completed provider test. Do not equate an inventory generated from authoritative sources with independent evidence that those sources discover everything. ^v1
