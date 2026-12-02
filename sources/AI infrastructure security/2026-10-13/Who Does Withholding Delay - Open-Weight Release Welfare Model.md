---
type: source
kind: paper
title: "Who Does Withholding Delay? A Welfare Model of Open-Weight AI Release Under Asymmetric Proliferation"
author: ["Commey, Daniel"]
issued: 2026-07-24
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.22957"
arxiv: "2607.22957"
accessed: 2026-10-13
tier: 2
areas: ["AI infrastructure security"]
topics: ["Open-weight release governance and staged access"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Who Does Withholding Delay?

**Provenance.** Found in release-governance searches. Reading agent read the current v2 PDF, §§1–3,5.1,8–9 (pp.1–4,8–9,16–18). Initial July 24 edition used the subtitle A Game-Theoretic Model; v2 revised October 8, 2026 uses A Welfare Model. The bibliography helper verified the current title and initial issuance date.

**Who is behind it.** Single-author preprint. Affiliation and funding were not found in the sections read. This is a formal scenario model; published capability/release records are background rather than calibration data.

## Facts

- Winning-policy shares in parameter sweeps "carry no probability or confidence interpretation" (§5.1, p.9). As of October 8, 2026; original methodological warning. Three deterministic designs each contain 2,048 parameter points across thirteen inputs. ^f1

## Views

- Commey compares controlled hosting, a defender-first window, safeguarded weights and unrestricted release. Faster adversary substitution can erase withholding's delay advantage, but the ranking also depends on defensive coverage, opportunistic misuse, safeguard friction and irreversible harm. Sophisticated attackers are assumed able to strip defaults; every policy can win under some assumptions (§§2–3,8–9). ^v1

## Summary

The model asks whom withholding actually delays when attackers and defenders have different alternatives. Its policy ranking depends on actor-specific access and adoption rather than a binary assumption that withheld weights are unavailable to everyone. The parameter exploration illustrates conditional possibilities and sensitivity, not the likelihood that a particular release policy is best.

Its value is in identifying quantities that would make a decision better informed. A practical investigation could measure how quickly relevant defenders put a capability to use, how much of the vulnerable environment they cover, and which comparable systems an adversary can acquire during the same interval. These are this lane's proposed empirical priorities, not estimated acquisition rates from the paper.

The distinction between a formal optimum and an operational recommendation matters especially for staged release. An optimal window calculated from assumed rates cannot tell an operator how long to wait unless those rates and the relevant harm function are grounded in evidence. A short delay might enable protective deployment in one domain and have little effect in another.

It does not demonstrate that openness, safeguards or withholding reliably improves welfare in current frontier deployments.

## Key numbers

- Three designs × 2,048 deterministic points; thirteen inputs (§5.1; ^f1). The shares are not probabilities.

## Methods and limits

- Formal welfare comparison with uncalibrated scenario sweeps. Coupled contests, common shocks and defensive spillovers to attackers are excluded in the model discussed.
- Selected v2 sections read; no empirically estimated acquisition or adoption rates established.
