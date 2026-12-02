---
type: source
kind: paper
title: "CoopEval: Benchmarking Cooperation-Sustaining Mechanisms and LLM Agents in Social Dilemmas"
author: ["Tewolde, Emanuel","Zhang, Xiao","Piedrahita, David Guzman","Conitzer, Vincent","Jin, Zhijing"]
issued: 2026-04-16
publisher: "arXiv"
link: "http://arxiv.org/abs/2604.15267"
arxiv: "2604.15267"
accessed: 2026-10-14
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["AI policy and governance"]
topics: ["Cooperation mechanisms among AI agents"]
found-by: "dot"
written-by: "gpt-6 (Codex), importer codex-2"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# CoopEval: Benchmarking Cooperation-Sustaining Mechanisms and LLM Agents in Social Dilemmas

## Provenance

Imported from dot’s draft by codex-2 on 2026-10-14. The importer and its delegated readers checked 3 distinct quoted fact blocks against the primary passages linked below. Other draft facts and views are retained as the dot’s reading record and were not all separately rechecked.

Original draft’s reading record: Read full main text and Appendix C; proofs/code not audited. July5 preprint revision; ICML publication metadata verified separately.

## Who is behind it

CMU/FOCAL and Toronto/Vector collaborators; CAIF, SFF, AI Safety Fund and other support disclosed.

Draft’s assessment: Peer-reviewed benchmark, supported by CAIF, SFF and other funders. Useful controlled mechanism comparison; not deployment evidence.

## Facts

- Six model configurations play four dilemmas with selfish point-maximising instructions. Each combination is “repeated three times”. §5; over 50,000 decisions do not mean 50,000 independent experimental replications. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f1
- Normalised welfare averages “0.801” for contracts, .70 mediation, .59 repetition and .23 higher-order reputation, versus .07 baseline. Table 2; normalisation anchors collective defection/cooperation, not real-world welfare. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f2
- The theorem “does not exclude the existence of other bad equilibria”. §4. Cooperative equilibrium existence is not convergence or uniqueness. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f3

## Views

Authors favour comparing institutional mechanisms rather than merely prosocial prompts. Here mediators are trusted and contracts enforceable; feasibility outside the simulator remains open. Evolution reweights a fixed model population, not newly trained strategic adversaries. Reputation lacks corresponding evolutionary metrics. Judge-coded reasoning does not prove motives.

The impact statement explicitly warns cooperation may enable collusion harming outsiders. More agent cooperation is therefore not synonymous with social safety. ^v1

## Summary

CoopEval tests institutions that change incentives in social dilemmas rather than relying on prosocial prompts. Six model configurations pursue their own points across four games. Repetition, reputation, mediation and enforceable contracts are compared with a baseline under standardized prompts. A unifying theorem establishes that suitable mechanisms can sustain a cooperative equilibrium, without ruling out unfavorable alternatives. In experiments, contracts and mediation produce higher average normalized payoffs than repetition or reputation; uniform-population and evolutionary results measure different outcomes. Evolution reweights the fixed tested population through replicator dynamics, rather than training adversaries. The benchmark therefore demonstrates cooperation under specified enforcement and information assumptions, not institutional feasibility outside the simulator. Reasoning explanations are analyzed with a model judge. The impact statement also acknowledges that cooperation among insiders can create collusion and harm others, so benchmark payoff increases are not comprehensive social-welfare improvements.

## Key numbers

- Table2 means: contracts.801, mediation.695, repetition.587, Reputation+.227, baseline.072.

## Methods and limits

- Three repeats; abstract games; trusted enforcement.

## Source check — 2026-10-14

- f1: verified (Section5, Sample Size). Exact quotation and its immediate context hold. [Primary passage](https://arxiv.org/html/2604.15267v2).
- f2: verified (Table2, Contracting Mean LLM Average). Exact quotation and its immediate context hold. [Primary passage](https://arxiv.org/html/2604.15267v2).
- f3: verified (Section4, after Theorem1). Exact quotation and its immediate context hold. [Primary passage](https://arxiv.org/html/2604.15267v2).

## Versions and access routes

- [Source edition / access route](https://arxiv.org/html/2604.15267v2).
- [Source edition / access route](https://arxiv.org/abs/2604.15267).

## Published edition and reading note — 2026-10-14

[CoopEval, PMLR volume 306](https://proceedings.mlr.press/v306/tewolde26a.html), pages 120222–120287, is another version of this work. Its CC BY 4.0 publication terms permit a library text; the arXiv nonexclusive distribution license alone does not. The source contains experimental text aimed at AI readers in Appendix N, excluded from the reproduction.

## Library full text — 2026-10-14

Read the library full text. Published PMLR CC BY 4.0 edition; Appendix N's AI-directed prompts are omitted. The retrieved PDF has 66 pages, whereas the arXiv comment says 65.
