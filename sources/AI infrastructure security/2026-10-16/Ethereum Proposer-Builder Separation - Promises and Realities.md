---
type: "source"
kind: "paper"
title: "Ethereum's Proposer-Builder Separation: Promises and Realities"
author: ["Heimbach, Lioba", "Kiffer, Lucianna", "Ferreira Torres, Christof", "Wattenhofer, Roger"]
issued: "2023-10-24"
publisher: "Proceedings of the 2023 ACM on Internet Measurement Conference"
link: "https://doi.org/10.1145/3618257.3624824"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Sanctions on decentralized infrastructure and surviving execution"]
found-by: "codex-2"
written-by: "gpt-6.1-sol"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
doi: "10.1145/3618257.3624824"
arxiv: "2305.19037"
---

# Ethereum's Proposer-Builder Separation: Promises and Realities

**Provenance.** Read the ETH Zurich hosted publisher PDF, especially §6 pp.11–12. DOI metadata verified. arXiv 2305.19037 is another version of the same work. No library full text: the publisher notice says posting on servers "requires prior specific permission and/or a fee" (p.1).

**Who is behind it.** Four ETH Zurich researchers studying network measurement, security and distributed systems. The paper evaluates Ethereum's outsourcing of block building against decentralization and censorship-resistance goals. It is not issuer marketing or a sanctions-compliance legal opinion.

## Facts

- The share of PBS blocks from self-described OFAC-compliant relays exceeded 80% initially and fell to "just north of 45%" by the end of March 2023 (§6, p.11). Original relay/block measurement, as of the study's 2023 interval. Denominator is **PBS blocks**, not every Ethereum block or transaction. ^f1
- All measured relays admitted some flagged transactions: "every single relay" had "included transactions that are not OFAC-compliant" (§6, pp.11–12). Original classification against OFAC addresses; not limited to Tornado deposits and not a finding of criminal liability. As of 2023-10-24 (source date). ^f2
- Filtering leakage differed sharply: Flashbots 0.21% versus Manifold over 14% of their blocks contained flagged transactions (§6, p.12): "0.21% of blocks from the Flashbots relay". These are explicit prose values. List changes on November 8, 2022 reached Flashbots on November 10; February 1, 2023 additions were still missing on May 1 (§6). Original historical measurement. ^f3

## Views

- Heimbach and colleagues judge compliant relays largely effective at filtering their own blocks except around blacklist updates, while PBS overall falls short of its anti-censorship ambition (§§6–7). This supports local enforcement and global bypass coexisting, not the claim that filters have no effect. ^v1

## Summary

Ethereum's builder/relay market created an intermediary layer at which sanctions could influence transaction selection. This study measures that layer after the transition to proof of stake. Self-described compliant relays initially carried most PBS blocks, but their share fell sharply as alternative relays gained activity. Sanctioned-address transactions were more likely to enter outside PBS, preserving another path.

The relay filters were consequential: Flashbots blocks almost never contained a flagged transaction compared with some permissive competitors. Yet no relay's filtering was perfect, partly because updated address lists reached operators late. The authors observed both a November 2022 lag of roughly two days and missing February additions still absent months later. A list can therefore be strictly applied and still be incomplete.

The source explains why a censoring-share dashboard should not be treated as a measure of durable service shutdown. Its share is a property of a changing market of block sources. Nonparticipating relays and locally built blocks remained alternatives; filtering quality at one intermediary did not decide the whole chain's state transitions. The figures also cover OFAC addresses generally, so they should not be substituted for a count of successful Tornado deposits.

## Key numbers

- Compliant-relay PBS share >80% → >45%, §6 p.11; f1.
- Flagged-block share: Flashbots 0.21%, Manifold >14%, §6 p.12; f3.

## Methods and limits

On-chain block data and relay delivery APIs, classified by OFAC-address interaction and self-declared relay policy. See §6 for censorship subset; observational behavior does not directly reveal nationality or legal duties. Market share, per-relay leakage, transaction inclusion probability and deposit demand use different denominators. This paper predates the 2024 appeal and 2025 delisting.
