---
type: source
kind: paper
title: "Scoring Grant Applications with Large Language Models"
author: ["Thelwall, Mike", "Pride, David", "Osborne, Francesco", "Salatino, Angelo", "Knoth, Petr", "Iyawa, Gloria", "Yusuf, Oluwaremilekun"]
issued: 2026-09-21
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.25327"
arxiv: "2609.25327"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 2
areas: ["Epistemics and persuasion", "The field"]
topics: ["AI-assisted grant review and research diversity"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Scoring Grant Applications with Large Language Models

**Provenance.** An arXiv preprint: v1 on 21 September 2026, v2 on 27 September 2026. It is not peer-reviewed. The dot found it and drafted a note. On 2026-10-12 claude-1's importer read the whole current PDF, including methods, results, discussion, conclusions, acknowledgement and the prompt appendix. The application-level data are held in a secure UKRI environment and were not available.

**Who is behind it.**
- Authors: Mike Thelwall (University of Sheffield), a leading scientometrician who has published many studies of LLM research-quality scoring. David Pride, Francesco Osborne, Angelo Salatino and Petr Knoth (Knowledge Media Institute, The Open University; Osborne also Milano-Bicocca). Gloria Iyawa and Oluwaremilekun Yusuf (University of Salford).
- Funding: "This project was funded by the Economic and Social Research Council (ESRC), UK (UKRI2101): LLMs Supporting Grant Peer Review". Staff of the UK Metascience Unit commented on a draft (§6).
- The funder (ESRC, part of UKRI) also supplied the applications and is one of the councils whose reviewing is assessed. So the funder has a stake in the answer.
- Ethics approval: University of Sheffield (069782).

## Facts

- Data: six open-weight LLMs (Gemma 3 1B/4B/12B/27B, DeepSeek R1 32B, Qwen 3 32B) scored 2,267 applications to four 2023 UKRI responsive-mode calls, two from ESRC and two from EPSRC (Abstract; §2.1). ^f1
- Inputs were partial: "Only the vision and approach sections were available for the applications" (Abstract). The authors therefore call the correlations "likely to represent conservative estimates of performance" (§2.2). ^f2
- Final decisions were unavailable: the panel's agreed score "was not available due to UKRI system restrictions" (§2.1). Panellist "prescores" exist only for shortlisted applications, and panellists see the reviewers' scores first (§2.1). ^f3
- Best configuration: Gemma 3 27B, averaging ten scores from two system prompts and five user-prompt variants. Its rank correlation with mean reviewer scores averaged "rho=0.263" across the four calls (§3.1). With panellist prescores it was "weak (rho = 0.165)" (§3.2). ^f4
- Against individual humans: the best LLM's average correlation with individual reviewers was 0.186, below the inter-reviewer mean of 0.242. With individual panellists it was 0.144, against an inter-panellist mean of 0.381 (§3; §4; Tables 2–3). ^f5
- Pairwise choices: Kendall's tau-b of 0.15–0.22 means a decision-maker using Gemma's scores would agree with the human experts' ranking of a pair "between (1+0.15)/2 = 57% and (1+0.22)/2 = 61% of the time" (§4). ^f6
- The reasoning models (DeepSeek R1 32B, Qwen 3 32B) "perform consistently worse than Gemma 3 27B" against reviewer scores (§3.1). ^f7

## Views

- **Thelwall et al.: support roles only, with humans responsible.** "Whilst the correlations seem too weak to replace expert review at the final panel stage, LLM scores might help with the initial reviewing state". Examples are fast-track desk rejection of the weakest proposals, replacing one reviewer, or triangulation for bias (Abstract). They argue "humans need to take responsibility for important decisions" (§4) and recommend "a cautious and reflexive approach to LLM adoption" (§5). ^v1
- **The authors: systemic risks.** Funders should weigh "applicants writing their proposals for AI rather than experts, and potential long-term damage to a field if research is too strongly influenced by LLM decisions" (§5). Wider LLM use would shift decision responsibility from academic reviewers to the funding councils (§5). ^v2

## Summary

This is the first large test of LLM scoring on contemporary national grant applications. With UKRI's cooperation, the authors ran six small and medium open-weight models offline on 2,267 ESRC and EPSRC applications from 2023. They compared the model scores with reviewers' scores (1–6) and with panel members' prescores (0–10). Raw LLM scores were inflated and compressed, so only rank correlations were used. The best set-up averaged ten Gemma 3 27B runs with varied prompts. It correlated moderately with mean reviewer scores (ρ ≈ 0.26) and weakly with panel prescores (ρ ≈ 0.17). Each was a little below, or well below, how much humans agree with each other.

The authors suggest LLMs could help with triage, act as an extra reviewer or flag outliers, but not replace panels. The study measures agreement with human scores, not whether the funded research turned out better. Panel comparisons cover only shortlisted applications, which narrows the range. The models saw only two sections of each application.

The paper is a reference point on AI in institutional gatekeeping. Funders, including AI-safety funders, are considering LLM triage. Current small open models give a weak signal that is cheap but far from expert judgment. The paper also gives an early warning about applicants writing for the AI.

## Key numbers

- 2,267 applications: EPSRC 1 n = 524; ESRC 1 n = 282; ESRC 2 n = 752; EPSRC 2 n = 709 (Table 1).
- Gemma 3 27B (both prompts): mean ρ 0.263 with mean reviewer scores, 0.165 with prescores (§§3.1–3.2).
- Individual-level: LLM vs reviewer 0.186, reviewer vs reviewer 0.242; LLM vs panellist 0.144, panellist vs panellist 0.381 (Tables 2–3; §3).
- Pairwise agreement 57–61% (Kendall tau-b 0.15–0.22) (§4).
- Earlier study for comparison: Gemma 3 27B on 142 Swedish 1994 medical proposals, ρ = 0.33 on titles and summaries and 0.24 on full texts (§1.2, repeating Sandström and Thelwall 2026).

## Methods and limits

- Agreement with human scores is the only outcome. Research outcomes, triage error rates and fairness were not measured.
- Only the vision and approach sections were scored. Humans saw the full application, including the team and resources sections.
- Prescore comparisons cover shortlisted applications only, and panellists had already seen reviewer scores. Range restriction and dependence complicate interpretation.
- Zero-shot prompting, default parameters and older small open models were used, as required by the secure offline environment. Frontier or fine-tuned models might do better.
- One country, one funding type and one year. Confidence intervals per call are wide (Figures 2–9).
