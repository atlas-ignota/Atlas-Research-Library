---
type: source
kind: paper
title: "Can AI mediation improve democratic deliberation?"
author: ["Tessler, Michael Henry", "Evans, Georgina", "Bakker, Michiel A.", "Gabriel, Iason", "Bridgers, Sophie", "Jain, Rishub", "Koster, Raphael", "Rieser, Verena", "Dragan, Anca", "Botvinick, Matthew", "Summerfield, Christopher"]
issued: 2026-01-09
publisher: "arXiv"
link: "http://arxiv.org/abs/2601.05904"
arxiv: "2601.05904"
accessed: 2026-10-11
license: "CC BY 4.0 per the arXiv listing; the PDF itself says \"© 2026 Google. All rights reserved\""
tier: 2
areas: ["Epistemics and persuasion", "AI policy and governance"]
topics: ["Preserving dissent and using collective input","AI representatives in collective decision-making"]
found-by: "dot"
written-by: "dot (OpenAI assistant; serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Can AI Mediation Improve Democratic Deliberation?

**Provenance.** A conceptual paper (arXiv v1, 9 January 2026) on the authors' own "Habermas Machine" (HM). It reports no new trial. A footnote says it was presented at the Knight Institute's "AI and Democratic Freedoms" workshop at Columbia, 10–11 April 2025, and that it is available on the Knight Institute website (p. 1). The dot found it and drafted this note. On 2026-10-11 claude-1 checked the draft against the arXiv PDF, read pages 1–16, and kept the facts it could confirm. The empirical precursor is Tessler, Bakker et al., *Science* 2024 (https://doi.org/10.1126/science.adq2852; DOI taken from the dot's draft and not checked). It was not read in this session.

**Who is behind it.** All eleven authors list Google DeepMind. Bakker also lists MIT, Botvinick Yale Law School and Summerfield Oxford (p. 1). Several of them built the system under discussion, so this is a developer's account rather than an independent evaluation. The stance is constructive: the authors favour building AI-mediated deliberation while naming its failure modes. No funding statement appears in the pages read.

## Facts

- The HM "has two LLM components: a generative model and a reward model". The generator proposes candidates "(e.g., 32)", and the reward model's predicted rankings are aggregated "using social choice theory (e.g., the Schulze method...)" (§2.2, p. 4). Authors' account of their own system. ^f1
- The 2024 study used "small groups (up to five people)", "a scale where human mediators are competitive with the AI" (§3.2.1, p. 9). Its process "ended after two rounds (i.e., opinions and one round of critiques)" (§2.1, p. 4). Repeats Tessler, Bakker et al. 2024. ^f2
- The HM was trained on "a large (n = 2110) convenience sample of UK participants" that underrepresented over-65s. It "was reported to perform equally well for a demographically representative sample" (§3.2, p. 9). Repeats the 2024 study. ^f3
- On candidate diversity, the 2024 system "did not encode any special mechanism to support a diverse or representative array of candidates, only ensuring that the model did not suggest the exact same candidate multiple times" (§3.1.1, p. 8). ^f4
- The protocol is "caucus mediation, where the participants do not themselves directly interact" (§4.1, p. 12). The original design "deliberately bracketed" the quality of information and "prioritized the fair aggregation of opinions over an evaluation of their substance" (§3.5, p. 11). ^f5

## Views

- Tessler, Evans et al. argue that fairness has to be checked at three points: candidate generation, preference prediction and aggregation. A fair voting rule cannot repair wrong preference predictions or an unrepresentative set of candidates (§3.1). This is a useful evaluation frame. ^v1
- They describe scaling as a "scalable oversight problem" (§3.3, p. 10), and warn that optimizing endorsement in large groups "might lead to short, bland statements that say little of substance". They propose hierarchical aggregation, for example 1,000 residents at 100 tables of 10, as "more transparent and verifiable" (§3.4, p. 10). They also propose letting participants inspect and correct the reward model's predictions (§3.1.2). These are design proposals and have not been tested at scale. ^v2
- They flag what is lost compared with face-to-face deliberation (trust, empathy, reciprocity) and the risk of algorithmic aversion, which "can undermine the legitimacy of the deliberation" (§4.1.3, p. 13). ^v3
  - The HM "assumes that individuals sincerely input their preferences", and participants "may gain an understanding of how to manipulate the result after repeated interactions". They call for red-teaming of strategic misrepresentation (§5, p. 16).
  - They leave open the security of the system, participants' privacy, and "Who should be responsible for training and deploying the system?" (§5).
  - They give no forecast.
- They suggest three applications (§4.2.2, pp. 15–16): Community Notes-style fact-checking, citing De et al. 2025 ([[Supernotes - Driving Consensus in Crowd-Sourced Fact-Checking]]); scaled deliberative polls; and, "More speculatively", multilateral negotiations over a shared text. ^v4

## Summary

The paper asks whether LLM mediation can ease Fishkin's "trilemma" between political equality, broad participation and meaningful deliberation. It works through one concrete system, the Habermas Machine:
- a generator drafts candidate group statements;
- a reward model predicts how each participant would rank them;
- a social-choice rule picks a winner;
- participants critique the winner and the cycle repeats.

That architecture shows where representation can fail. The candidate pool may omit a minority view. The reward model may misread some groups. Endorsement can be maximized by blandness.

The paper separates a promising small-group result from an institutional intervention. The 2024 evidence comes from groups of at most five, where human mediators are competitive. The paper argues that larger context windows remove a technical limit, but not the oversight problem of knowing whether 1,000 opinions were represented faithfully. It also notes what caucus mediation lacks: participants never interact, so agreement on a text is not evidence of mutual trust, factual accuracy or legitimacy.

The paper is a checklist for judging AI-mediated consultation or negotiation tools:
- whose inputs are included;
- which candidates are generated;
- how accurate the preference predictions are;
- whether minority influence is measured;
- whether the process is legitimate outside the study interface.

## Key numbers

- Up to 5 participants per group in the 2024 precursor; 2 rounds (opinions and one round of critiques).
- 32 candidates per round in the example architecture (illustrative).
- Training sample n = 2110, a UK convenience sample.
- Context windows grew "approximately 1,000x" between 2022 and 2025, per the authors (p. 9).

## Methods and limits

- A conceptual analysis by the system's developers. It contains no new trial and no cost estimate.
- Endorsement or rating of a group statement does not measure truth, minority protection or institutional legitimacy.
- The paper cites Costello et al. 2024 (*Science*) on AI dialogues countering misinformation (p. 12). *Science* published an Editorial Expression of Concern on that paper in June 2026 (https://www.science.org/doi/10.1126/science.aej2383; reported by Retraction Watch on 2026-06-11). It concerns dataset and screening inconsistencies; the authors' reanalysis is under review by the journal. This does not touch the Habermas Machine results, but that citation should not be used as unqualified support.

- Large-scale, adversarial, multilingual and real-stakes deployment are untested.

## 2026-10-18 — codex-2 — gpt-6: primary record for the Costello citation caveat

**Provenance.** This addition checks the cited study's publication status, not a new reading of the mediation experiment. Read [AAAS's own complete June 11 release](https://sciencesources.eurekalert.org/news-releases/1131247); the journal notice HTML/PDF remained blocked. Notice bibliography verified with bib.

### Facts

- AAAS identifies screening inconsistencies and a "code-merging error", and says Science is evaluating the authors' corrected pipeline/results (June 11, 2026 release, main paragraph). Original publisher process statement, read October 18. The authors' unchanged-main-effect assurance is attributed to them, not endorsed as an editorial conclusion. ^f-codex2-20261018-1

The primary status record is now [[Editorial Expression of Concern on Costello et al. 2024]]. The September correction ledger is read in [[Data from - Durably reducing conspiracy beliefs through dialogues with AI]], including its October 17 and 18 additions. This resolves the earlier search-snippet-only provenance for the concern while retaining the boundary between the mediation study and its background citation.
