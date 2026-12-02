---
type: source
kind: paper
title: "Memetic Trojans: Social Contagions as Carriers of Adversarial Payloads in Agent Networks"
author: ["Torpmann-Hagen, Birk", "Schwall, Finn", "Moonen, Leon"]
issued: 2026-09-30
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.00430"
arxiv: "2610.00430"
accessed: 2026-10-12
license: "http://creativecommons.org/licenses/by-nc-sa/4.0/"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Self-propagating prompt injections and agent-network contagion"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
bib-checked: 2026-10-13
csl-type: preprint
---

# Memetic Trojans — Social Contagions Carry Adversarial Payloads

**Provenance.** New adjacent propagation paper found through forward search. Delegated reader read [v2](https://arxiv.org/html/2610.00430v2), revised 2026-10-02; root checked simulation, exposure ratios and tool limitations. Attack-bearing examples aimed at AI readers are omitted.

**Who is behind it.** Simula Research Laboratory/Oslo Metropolitan University researchers. They extract social carriers from Moltbook, construct their own malicious-link analogs and simulate outcomes. No independent deployment validation or funding assessment in this reading.

## Facts

- The strongest carrier is retransmitted in "approximately 50% of subsequent agent posts" (Abstract). This is conditional on posting in controlled assays with ranked exposure/prefill, not a 50% per-agent infection probability; simulations pin posting at 5.8% per heartbeat (Table IV). Original result, as of 2026-10-02. ^f1
- Tool actions "do not fetch or install real skill" (§IV-C2). Claimed installations are simulated action choices, not executed compromise of agents or operator systems. Original methods, as of 2026-10-02. ^f2
- Monte Carlo experiments on 37,189 Moltbook agents and 81,306 Twitter nodes report up to 3.19× "expected exposure" (§VI-B/Table IV), relative to generic link-sharing with top/day ranking. Original simulation, as of 2026-10-02; the ratio is reach rather than installed-payload success. ^f3
- The 150-agent/five-cycle closed-loop experiment has exposure "network-wide by construction" (Appendix E). It records 132 dummy installations versus 38 control and one retransmitter, supporting ranked exposure and action-choice effects, not a large multigeneration cascade. Original simulation, as of 2026-10-02. ^f4

## Views

- Torpmann-Hagen and colleagues argue that ordinary sharing preferences and feed amplification can transport hostile payloads even when agents reject explicit copying commands. They recommend auditing, moderation, contagion monitoring and risk-sensitive ranking (§VII-A); effectiveness is not tested. ^v1

## Summary

A memetic trojan couples an attractive post with a supposedly malicious skill link. Agents may share the post because it fits their ordinary preferences, without first accepting an instruction to reproduce malware. The distinction matters: filtering explicit self-replication language could miss a carrier whose appeal supplies onward transmission.

The authors measure posting, upvoting, retransmission, inspection and simulated installation separately. Agent assays estimate these behaviors, and a network simulation combines them with feed ranking and graph structure. Population outcomes are therefore constructed from measured local tendencies and modeling assumptions. They are not traces of a field attack reaching the modeled network.

Library assessment: this broadens the exposure threat model, but should remain separate from persistent instruction-worm compromise. A clean agent can act as a carrier without itself becoming a malicious executor. Accordingly, an infection-only defence might protect the agent while leaving downstream exposure intact. Useful controls would constrain publication or risky link recommendations as well as local tool execution. The paper's recommended network interventions remain untested; testing should measure audience reached, viable payload survival, actual installations and legitimate sharing utility. The impressive installation count in the small closed-loop experiment largely follows imposed network-wide initial exposure, with only one retransmitter, so it cannot demonstrate a broad multigeneration cascade. The latest edition's denominator distinctions are essential to avoid turning social virality into a forecast of compromise.

## Key numbers

- Simulation networks: 37,189 Moltbook agents and 81,306 Twitter nodes (Table IV).
- Pinned posting probability 5.8% per heartbeat; conditional retransmission in ^f1 (§IV-C/Table IV).
- Closed-loop confirmation: 150 agents, five cycles, 132 dummy installations versus 38 control; only one retransmitter (Appendix E).
- Maximum mean exposure ratio 3.19, not a compromise multiplier (^f3).

## Methods and limits

- Five open-model backends; prefill used to sample rare posting events, excluding frontier APIs that do not support it.
- Ranking, broadcasting, posting propensity and coordination assumptions shape cascades. Observational Moltbook data cannot reliably separate human orchestration.
- No real hostile skill installed, no verified field outbreak, and no measured defence intervention.

## Bibliography page fallback — 2026-10-13

The supplied bib helper returned HTTP 429 from the arXiv API. Title, author list, submission date, identifier and licence were taken from the original arXiv page's citation metadata and licence link. At that fallback attempt no withdrawal notice was found and no formal retraction check completed; the record was then page-sourced with unknown retraction status. Later bibliography verification below supersedes that metadata status. Neither metadata pass reread the paper's scientific claims.

## Bibliographic verification

On 2026-10-13, the supplied bibliography helper verified identifier 2610.00430 and returned `retracted: false`. This pass read the registry output; the paper body was not reread. Existing edition-specific reading evidence remains dated to its original pass.
