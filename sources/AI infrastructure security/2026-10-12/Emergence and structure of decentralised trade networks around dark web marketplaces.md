---
type: source
kind: paper
title: "Emergence and structure of decentralised trade networks around dark web marketplaces"
author: ["Nadini, Matthieu", "Bracci, Alberto", "ElBahrawy, Abeer", "Gradwell, Philip", "Teytelboym, Alexander", "Baronchelli, Andrea"]
issued: 2022-03-31
publisher: "Scientific Reports"
link: "http://dx.doi.org/10.1038/s41598-022-07492-x"
doi: "10.1038/s41598-022-07492-x"
arxiv: "2111.01774"
accessed: 2026-10-12
license: "https://creativecommons.org/licenses/by/4.0"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Darknet market takedowns and migration"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Emergence and structure of decentralised trade networks around dark web marketplaces

**Provenance.** Primary follow-up to the starting migration study, read by a parallel reader from [City's published PDF](https://openaccess.city.ac.uk/28155/1/s41598-022-07492-x.pdf); I checked pair counts, closure response and funding passages. The arXiv and PMC versions are this same work.

**Who is behind it.** City, Oxford and Turing researchers with two Chainalysis authors. Chainalysis provided/preprocessed attributed transaction data. ESRC and the Turing Institute supported the research, the latter also through a PayPal gift. Authors declare no competing interests. Commercial entity-attribution expertise is useful but not independent validation.

## Facts

- The study analyzes "31 million" Bitcoin transactions around 40 markets, June 2011–January 2021 (Abstract; Methods). Users are "clusters of Bitcoin addresses", not verified people (Methods). Original, published 2022. ^f1
- There are "137,667" stable pairs formed by 106,648 entities, totaling $1.5 billion: 1.7% of pairs and 5% of user-to-user volume (Results, pp. 2–3). Stability is statistical excess repetition under a temporal null model. Original, same dataset. ^f2
- Across "33 closure events", stable pairs' transaction volume was "only marginally affected", while nonstable pairs' activity sharply stopped; within weeks stable-pair volume exceeded nonstable-pair volume (U2U network evolution/Fig. 4, p. 4). Original, closures through 2021, not exclusively police actions. ^f3

## Views

- Nadini and colleagues argue that durable direct relationships form a decentralized backbone beyond visible markets and recommend focusing enforcement analysis on users as well as services. The evidence is continued transaction activity, not verification that every transfer bought illicit goods. No forecast confidence is stated. ^v1

## Summary

The paper asks whether dark markets are only trading venues or also places where durable relationships originate. It studies transactions involving market users after their first market contact, including direct transfers that do not pass through the platform. It then identifies pairs that interact more often than expected in a temporal network model. A small minority of repeated pairs handles a disproportionately large amount of direct transaction volume.

Those pairs are more engaged with markets than other observed users. Yet their repeated exchanges survive the loss of a market. Across 33 closure events, nonstable relationships fade sharply, whereas stable-pair volume changes little and decays slowly over subsequent months. Within a few weeks, stable pairs account for more volume than nonstable pairs in the closure-centered networks. The result adds a continuity mechanism beyond migration to another large website: actors may continue interacting directly.

This interpretation has an essential limit. Blockchain transfers are visible, but their economic meaning is not. The researchers do not know the exchanged product or establish that each pair is a buyer and seller. A timing rule identifies pairs that first interact after both have visited a market; it cannot prove they met through that site. Stable relationships may also be classified partly by persistence visible across the observation window, which should caution against reading their survival as a randomized effect.

It does not show that decentralized trading software itself survived a comprehensive takedown, or that rogue AI inference can continue without removable hosts. The dataset overlaps the Chainalysis research programme behind the starting study; these papers provide different analyses, not fully independent replication. Privacy currencies, alternative payment methods and unlabelled entities remain outside the measurement.

## Key numbers

- 40 markets, 31 million transactions, June 2011–January 2021 (Abstract/Methods; ^f1).
- 137,667 stable pairs; 106,648 entities; $1.5 billion exchanged; 1.7% of pairs and 5% of direct volume (Results pp. 2–3; ^f2).
- 33 closure events; stable-pair volume overtakes nonstable volume within weeks (p. 4/Fig. 4; ^f3).

## Methods and limits

- Attributed Bitcoin clusters, temporal null-model significance and first-observed contact proxies; no independently verified actor roles, goods or deliveries.
- Repeated-use stability is distinct from market migration. Events pool different reasons for closure; no pure takedown treatment effect.
- The paper's market-meeting counts differ in prose and Table 2 (37,192 versus 37,129). Do not reuse that count without resolving the discrepancy.
