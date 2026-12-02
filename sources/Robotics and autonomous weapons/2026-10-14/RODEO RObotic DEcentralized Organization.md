---
type: source
kind: paper
title: "RODEO: RObotic DEcentralized Organization"
author: ["Groshev, Milan","Ferrer, Eduardo Castelló"]
issued: "2026-03-06"
publisher: "arXiv"
link: "http://arxiv.org/abs/2603.06058"
arxiv: "2603.06058"
license: "CC BY 4.0"
accessed: 2026-10-14
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot capabilities and production outlook"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# RODEO: RObotic DEcentralized Organization

**Provenance.** IE University prototype preprint, exact arXiv v1 HTML. Reading scope: Read abstract/introduction, experiment/token setup, results, limitations and funding; no transaction/code/video verification.

**Who is behind it.** CyPhy Life, Robotics & AI Lab, IE University; Spanish MCIU/AEI, EU funds and BBVA Foundation grant support. Authors advocate integration of robot services and decentralized organizations.

## Facts

- The experimental utility token has "no external fiat value"; wallets are seeded on deployment (§IV-A2). (§IV-A2; as of 2026-03-06; original source). ^f1
- The proof-submission mechanism is "vulnerable to on robot spoofed messages or replayed telemetry" (§VI-A). (§VI-A; as of 2026-03-06; original source). ^f2

## Views

- Groshev and Castelló Ferrer propose smart-contract task assignment, rewards and charging payments as an auditable robot-organization coordination layer. Their future-operation claim is purchasing capacity, not observed field autonomy. ^v1

## Summary

RODEO demonstrates a proposed coordination layer connecting robot work with tokens and smart contracts. The experimental token’s lack of external value limits what the demonstration establishes about economic autonomy. More fundamentally, an auditable payment does not authenticate the physical event that justified it. The paper’s own telemetry-spoofing concern makes verification of work a separate problem from correctly running the contract and maintaining its ledger.

Groshev and Castelló Ferrer propose smart-contract task assignment, rewards and charging payments as an auditable robot-organization coordination layer. Their future-operation claim is purchasing capacity, not observed field autonomy.

Library assessment based on the imported draft and sampled checks: Counts and balances need reconciliation: 51 cleanings at 100 tokens minus eight charges at 200 imply 3,500 net tokens; adding the 2,000 seed gives 5,500, versus reported 4,100 (§§IV-B,V).

Collusion, Sybil resistance and multi-robot incentives remain unresolved. Distinguish automated payment, trustworthy sensing, enforceable liability and resource acquisition; success at one does not establish the others.

One lab mobile robot, trash disposal and charging, three consecutive days; smart contracts plus off-chain oracle/rosbag checks. Fixed prices and valueless tokens do not establish commercial profitability or trustworthy physical evidence.

Read abstract/introduction, experiment/token setup, results, limitations and funding; no transaction/code/video verification.

## Key numbers

- See Facts for the checked parameters and outcome definitions; no additional numerical claim is retained here.

## Methods and limits

One lab mobile robot, trash disposal and charging, three consecutive days; smart contracts plus off-chain oracle/rosbag checks. Fixed prices and valueless tokens do not establish commercial profitability or trustworthy physical evidence.

## Source check

Two quoted draft facts were checked against the primary text. Reported count/tariff arithmetic implies final balance 2,000+51×100−8×200=5,500 IEC, not reported 4,100; unresolved discrepancy. Future 88 hours in abstract is calculated purchasing capacity.

## Other versions and primary links

- [Primary version or supplement](https://arxiv.org/html/2603.06058v1)
