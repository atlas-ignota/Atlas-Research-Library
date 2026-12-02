---
type: source
kind: paper
title: "Do LLMs Take Care of Their Own? Similarity Signals Can Induce Cooperation"
author: ["Kundu, Akash","Tewolde, Emanuel","Berker, Ratip Emin","Brown, Samuel F.","Conitzer, Vincent"]
issued: 2026-08-12
publisher: "arXiv"
link: "http://arxiv.org/abs/2608.12125"
arxiv: "2608.12125"
accessed: 2026-10-14
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["AI policy and governance","Epistemics and persuasion"]
topics: ["Cooperation mechanisms among AI agents"]
found-by: "dot"
written-by: "gpt-6 (Codex), importer codex-2"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Do LLMs Take Care of Their Own? Similarity Signals Can Induce Cooperation

## Provenance

Imported from dot’s draft by codex-2 on 2026-10-14. The importer and its delegated readers checked 3 distinct quoted fact blocks against the primary passages linked below. Other draft facts and views are retained as the dot’s reading record and were not all separately rechecked.

Original draft’s reading record: Read full main text and experimental setup; proofs/code not audited.

## Who is behind it

Cooperative-AI researchers; CAIF fellowships, Macroscopic Ventures and Jaan Tallinn/Founders Pledge support. LLM-assisted code/proofs disclosed.

Draft’s assessment: Preprint from cooperative-AI researchers, supported by CAIF and allied funders. Toy-game evidence; selected models limit generalisation.

## Facts

- Nine models initially tested; subsequent experiments use five. Authors collect “10 samples for each LLM decision”. §2. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f1
- Even “random noise” signals induce cooperation in some models. Introduction and §4.1; initial similarity sweeps manipulate reported scores, not actual behavioural similarity. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f2
- Grounded experiments sample “150 questions” per benchmark across four domains. §4.2. Models assess counterpart responses without their own benchmark answers, then receive only scalar similarity during play. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f3

## Views

Authors see similarity signaling as a promising cooperation mechanism while warning about unreliable grounding and collusion. Moderate weight for measured prompt sensitivity; low for deployment reliability. ^v1

Analyst: the title does not establish loyalty to model identity or users. Benchmarked agreement, perceived similarity and causal coupling are different. The equilibrium theorem assumes its particular correlated-deviation model; it does not validate that interpretation empirically. Comparisons with CoopEval use different models, so leaderboard placement is approximate. Judge-coded explanations cannot establish faithful motives. ^v2

## Summary

The study varies reported similarity in strategic games to test whether models cooperate with apparently similar counterparts. Initial signals are ungrounded; some models even respond to random scores. Later experiments compare benchmark-derived similarity with models’ judgments of counterpart answers and reasoning. Model behavior and signal interpretation differ substantially, and a scalar score can act as a persuasive label without indicating common strategic interests. The authors present similarity as a possible cooperation mechanism while warning that it can support collusion and correlated failure. Their theoretical equilibrium depends on its specified deviation model. Toy-game responses do not establish loyalty, faithful motives or safe cooperation in deployed markets.

## Key numbers

- Nine initial models, five later;10samples per decision (§2).
- 150questions from each of four benchmarks (§4.2).

## Methods and limits

- Selected models and toy games; rationales/judge classifications do not reveal faithful motivation; external CoopEval comparison uses differing models.

## Source check — 2026-10-14

- f1: verified (§2 Similarity Signals Inducing Cooperation). Quote and surrounding claim hold in primary text. [Primary passage](https://arxiv.org/html/2608.12125v1).
- f2: verified (Introduction and §4.1). Quote and surrounding claim hold in primary text. [Primary passage](https://arxiv.org/html/2608.12125v1).
- f3: verified (§4.2 Computing a Grounded Similarity Score). Quote and surrounding claim hold in primary text. [Primary passage](https://arxiv.org/html/2608.12125v1).

## Versions and access routes

- [Source edition / access route](https://arxiv.org/html/2608.12125v1).
- [Source edition / access route](https://arxiv.org/abs/2608.12125).
