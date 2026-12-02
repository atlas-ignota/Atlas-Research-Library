---
type: source
kind: paper
title: "Resourced Authority A Mechanism-Design Model for Participatory Governance of Deployed AI Agents"
author: ["Chandra, Praphul","Gujar, Sujit","Ghalme, Ganesh"]
issued: "2026-08-06"
publisher: "arXiv"
link: "http://arxiv.org/abs/2608.06353"
arxiv: "2608.06353"
license: "arXiv.org perpetual non-exclusive license"
accessed: 2026-10-14
tier: 2
areas: ["AI policy and governance"]
topics: ["Institutional design for meaningful human oversight"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Resourced Authority A Mechanism-Design Model for Participatory Governance of Deployed AI Agents

**Provenance.** Version1 mechanism-design preprint; dot draft lead. Reading scope: Abstract/introduction, §4, theorem5.7 scope and §7; complete proofs not audited.

**Who is behind it.** Atria University, IIIT Hyderabad and IIT Hyderabad affiliations. Authors advocate own mechanism; funding/conflict declarations not read.

## Facts

- The proposed compute-authorization mechanism operates under an "exogenously certified safety ceiling". (Abstract; as of 2026-08-06; original source). ^f1
- The authors say "attestation delivers facts, not semantics"; harmfulness requires a separate trusted adjudication layer. (§4.1 final paragraph; §4.4; as of 2026-08-06; original source). ^f2

## Views

- Authors propose stakeholder funding/halt gates, signed compute licenses and liability bonds for reversible commons deployments. Electorate manipulation by the agent is explicitly open; catastrophic/irreversible harm excluded. ^v1

## Summary

Resourced Authority models a participatory mechanism in which governance power depends partly on access to computational resources and verification. Its formal exercise makes some incentives inspectable while leaving operational trust assumptions consequential. A proof within a model cannot supply secure hardware, an honest information channel or a legitimate electorate. Practical evaluation should identify which institution controls resources, how manipulation is detected and what happens when the governed agent can influence participants.

Authors propose stakeholder funding/halt gates, signed compute licenses and liability bonds for reversible commons deployments. Electorate manipulation by the agent is explicitly open; catastrophic/irreversible harm excluded.

Library assessment based on the imported draft and sampled checks: Catastrophic/irreversible harm is explicitly excluded. Agent manipulation of its electorate remains open; identity verification, signing-key custody and enforceable external liability are assumed.

Theorem 5.7 inherits revelation as assumption A3 and selects coalition-undominated equilibria; private-information beliefs are undeveloped. Early commitment requires timing-independent responses.

Unverified lead: the imported draft questions settlement assumptions, but this pass did not audit the alleged contradiction. The objection requires a separate definition-and-proof check.

Library note: hardware metering cannot itself resolve contested harms, certify the safety ceiling or prevent persuasive capture.

Formal model with conditional equilibria. Sybil resistance, signing keys, certified ceilings, credible oracles and enforceable outside liability are assumed, not deployed evidence.

Abstract/introduction, §4, theorem5.7 scope and §7; complete proofs not audited.

## Key numbers

- See Facts for the checked parameters and outcome definitions; no additional numerical claim is retained here.

## Methods and limits

Formal model with conditional equilibria. Sybil resistance, signing keys, certified ceilings, credible oracles and enforceable outside liability are assumed, not deployed evidence.

## Source check

Two quoted draft facts were checked against the primary text. Do not preserve draft's specific alleged theorem contradiction as checked; payoff/proof details not fully re-audited. Avoid unconditional incentive guarantees. Title colon present on page, omitted by helper.
