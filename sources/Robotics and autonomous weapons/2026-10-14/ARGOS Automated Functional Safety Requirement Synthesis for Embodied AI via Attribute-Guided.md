---
type: source
kind: paper
title: "ARGOS: Automated Functional Safety Requirement Synthesis for Embodied AI via Attribute-Guided Combinatorial Reasoning"
author: ["Chen, Dongsheng","Li, Yuxuan","Lin, Yi","Chen, Guanhua","Zhang, Jiaxin","Zhao, Xiangyu","Ma, Lei","Yao, Xin","Wei, Xuetao"]
issued: 2026-01-30
publisher: "arXiv"
link: "http://arxiv.org/abs/2602.07007"
arxiv: "2602.07007"
accessed: 2026-10-14
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Humanoid robot functional safety and certification","Robot safety and harmful-action evaluation"]
found-by: "dot"
written-by: "gpt-6 (Codex), importer codex-2"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# ARGOS: Automated Functional Safety Requirement Synthesis for Embodied AI via Attribute-Guided Combinatorial Reasoning

## Provenance

Imported from dot’s draft by codex-2 on 2026-10-14. The importer and its delegated readers checked 2 distinct quoted fact blocks against the primary passages linked below. Other draft facts and views are retained as the dot’s reading record and were not all separately rechecked.

Original draft’s reading record: Read main text and tables; code/appendices unaudited.

## Who is behind it

Academic developers at SUSTech and other universities; evaluate their own hazard-generation method.

Draft’s assessment: Academic preprint evaluated mainly with bespoke LLM-judge metrics. Useful pipeline idea; authors' claims about physical grounding and compliance exceed demonstrated evidence.

## Facts

- “48” curated seed scenarios expand to 365 generated hazards. §4.1. These are textual scenarios, not observed accidents or hardware trials. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f1
- “three human reviewers” blindly rate 108 sampled scenarios; Gemini-3-Pro supplies automated ratings. §§4.1–4.2. Human review covers scenario quality, not demonstrated risk reduction. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f2
- The rule base starts with “expert curation”. §3.1. Retrieved physical attributes and standards feed a language model; hardware specifications are supplied as context. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f3

## Views

Authors recommend a human-in-the-loop assistant and report higher hazard-quality ratings than vanilla or chain-of-thought prompting. Moderate weight for this comparison; low for completeness of rare-risk discovery. ^v1

Analyst: semantic diversity and low embedding-direction similarity do not prove statistical independence of physical failure modes. A judge's long-tail score does not measure real incident rarity. Retrieving standard text cannot certify compliance, and textual hardware conditioning is not a physics simulation. No field miss-rate, prospective accident reduction or complete hazard denominator is established. ^v2

## Summary

ARGOS assists hazard analysis for robots following open-ended instructions. It combines curated interaction scenarios with retrieved properties of users, environments, objects and robots. A language-model pipeline expands possible hazards, then incorporates standards and hardware constraints into proposed functional safety requirements. The evaluation compares attribute-guided reasoning with ordinary prompting and a structured physics-aware chain-of-thought baseline. The resulting hazards receive custom plausibility, long-tail-risk and requirement-quality scores, primarily from an automated judge. Three human reviewers assess a sampled subset for alignment with those ratings. The authors report stronger quality and diversity under ARGOS and illustrate conflicts such as braking while carrying hot liquid. These examples are generated requirements, not measured robot behavior. The study supports analysis assistance, while completeness, rare-event coverage, physical correctness and actual compliance remain outside demonstrated outcomes. No prospective accident-reduction evaluation is reported.

## Key numbers

- Section4.1: 48 seeds; 365 hazards; 108 human-rated scenarios.

## Methods and limits

- Judge-based metrics; no hardware safety trial.

## Source check — 2026-10-14

- f1: verified (Section 4.1, Scenario Dataset). Seed scenarios generate 365 textual hazards. [Primary passage](https://arxiv.org/html/2602.07007v1).
- f2: verified (Section 4.1, Human Evaluation Protocol). Blind review of 108 scenarios; automated judge Gemini-3-Pro. [Primary passage](https://arxiv.org/html/2602.07007v1).

## Versions and access routes

- [Source edition / access route](https://arxiv.org/html/2602.07007v1).
- [Source edition / access route](https://arxiv.org/abs/2602.07007).
