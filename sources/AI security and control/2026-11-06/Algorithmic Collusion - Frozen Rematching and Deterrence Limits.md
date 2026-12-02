---
type: source
kind: paper
title: "Algorithmic Collusion Without Deterrence: Auditing the Punishment Mechanism in Q-Learning Pricing Agents"
author:
  - de Moraes, Kauê Lopes
  - De Losso, Rodrigo
issued: 2026-10-15
publisher: arXiv
link: http://arxiv.org/abs/2610.21867
doi: 10.1145/3858063.3858865
arxiv: "2610.21867"
accessed: 2026-11-06
license: "Header CC BY-SA 4.0; internal cc-license: by differs"
tier: 2
areas:
  - AI security and control
topics: ["Cooperation mechanisms among AI agents"]
found-by: codex-1
written-by: gpt-6
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Algorithmic Collusion Without Deterrence: Auditing the Punishment Mechanism in Q-Learning Pricing Agents

## Provenance

Original arXiv v2 (16 October 2026), identified from the dot draft and checked against downloaded HTML. Bibliography records first submission on 15 October; the read revision is later. The DOI identifies the associated ICAIF version, whose November conference was still future at access. Header CC BY-SA 4.0 differs from an internal by licence field; no full text is installed here.

Read edition: [https://arxiv.org/html/2610.21867v2](https://arxiv.org/html/2610.21867v2).

## Who is behind it

University of São Paulo authors; FIPE financial support explicitly acknowledged. Authors audit their own replication of a pricing-game experiment. ICAIF 2026 conference November 14–17 is future as of access.

## Facts

- The main population contains 1,024 co-trained pricing pairs, trained for two million steps with 10,000-step resets. Evaluation has "no learning, no exploration"; it therefore tests frozen policies. (3.2 Environment, training, and protocols). As of 2026-10-16; original author research/account. ^f1
- Across "2,000 random matchings", mean collusion index falls from 0.669 within trained pairs to 0.134 after rematching. This measures an index change, not collusion incidence or performance after relearning. (4.4 The dyad is the unit). As of 2026-10-16; original author research/account. ^f2
- An exact dynamic-programming best response against each fixed partner improves discounted profit "17.5% on average" across 2,048 agents, at discount 0.95. This does not show learning agents discovering that response. (4.5 What is deterred, and what is not). As of 2026-10-16; original author research/account. ^f3
- The faithful stopping-rule rerun contains "five pairs" and reports mean best-response gains of 10.4%. The later four-of-five agents wording changes the denominator without explanation. (5 Discussion, Reconciling with Calvano et al. (2023)). As of 2026-10-16; original author research/account. ^f4

## Views

- De Moraes and De Losso argue that return to high prices after an undercut does not identify selective punishment: upward shocks also return and exact multi-period deviations remain profitable. They interpret the result as pair-specific attraction and self-confirming behavior, rather than proving a general equilibrium theorem. Their claim concerns mechanism; they retain concern about high prices. ^v1

## Summary

The paper revisits a standard simulated pricing result: tabular Q-learning firms converge to supracompetitive prices, and prices recover after a forced undercut. Its contribution is to audit the proposed punishment mechanism using frozen learned policies. The authors enumerate the finite state space, perturb prices in both directions, rematch independently trained agents, compare scripted opponents and compute exact best responses. Recovery can follow many disturbances, while the exact optimizer finds profitable deviations that the usual one-period undercut does not reveal.

The main rematching result is a decline in mean collusion index from 0.669 to 0.134 over 2,000 matchings (§4.4). The mean optimized profit gain is 17.5% over 2,048 agents (§4.5). Neither is a market prevalence estimate. The protocol deliberately differs from its predecessor through finite training and resets; a five-pair faithful-protocol rerun is much smaller (§5). Continued adaptation could restore coordination, so frozen rematching does not establish lasting prevention. The original experiments support a narrower interpretation of a familiar test while leaving the observed high prices intact.

## Key numbers

- 1,024 trained pairs; 2,048 agents; 2 million training steps per pair (§3.2).
- Collusion index 0.669 to 0.134 over 2,000 frozen rematchings (§4.4); mean exact-response profit gain 17.5% (§4.5).

## Methods and limits

- One Bertrand-logit demand specification, a 15-price grid and discount 0.95; no market deployment or continuing-learning intervention evaluated.
- Exact policy audits and a small robustness rerun do not provide independent replication or a durability estimate.
