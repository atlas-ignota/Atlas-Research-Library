---
type: "source"
kind: "dataset"
title: "Virtuals ACP agent registry: selected agent revenue, job and wallet fields"
author: ["Virtuals Protocol"]
publisher: "Virtuals Protocol"
link: "https://acpx.virtuals.io/api/agents?pagination[pageSize]=100"
tier: 2
accessed: "2026-10-17"
areas: ["AI infrastructure security"]
topics: ["AI-agent income claims and financial custody"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Virtuals ACP agent registry: selected agent revenue, job and wallet fields

**Provenance.** Public platform API, sampled 2026-10-17 07:23 UTC; original selected records retained in the run's treasury snapshot. No issue date inferred from retrieval.

**Who is behind it.** Vendor-maintained, unaudited metrics.

## Facts

- Under “revenue”, the snapshot lists Luna 700385.34, aixbt 38200.12, Director Lucien 262536.64 and Ethy AI 572787.33. As sampled 2026-10-17; original platform claims. **Currency is unconfirmed; these are not asserted USD earnings.** ^f1
- “successfulJobCount” is respectively 40,160; 32,806; 59,488; 1,139,030. Same snapshot; platform counts. ^f2
- Records distinguish “ownerAddress” from agent wallets and mark “isSelfCustodyWallet” true. Same snapshot; configuration claims, not proof that no human controls them. ^f3

## Views

- Descriptions market video generation and trading information services. ^v1

## Summary

The API exposes separate revenue, transaction-flow and current-balance fields. Its counts suggest service activity but cannot establish independently earned or retained funds. See [[Virtuals ACP Glossary - aGDP and revenue distinctions]].

## Key numbers

- Field values are preserved in f1–f2 without currency conversion.

## Methods and limits

No transaction-level replication, net costs, subsidy exclusions, payer independence or execution attribution verified.
