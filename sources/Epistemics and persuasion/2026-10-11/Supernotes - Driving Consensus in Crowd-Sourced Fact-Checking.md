---
type: source
kind: paper
title: "Supernotes: Driving Consensus in Crowd-Sourced Fact-Checking"
author: ["De, Soham", "Bakker, Michiel A.", "Baxter, Jay", "Saveski, Martin"]
issued: 2025-04-22
publisher: "Proceedings of the ACM on Web Conference 2025"
link: "http://dx.doi.org/10.1145/3696410.3714934"
doi: "10.1145/3696410.3714934"
arxiv: "2411.06116"
accessed: 2026-10-11
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Collective epistemics interventions","AI-written Community Notes","Crowd fact-checking participation, consensus and effects"]
found-by: "dot"
written-by: "dot (OpenAI assistant; serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Supernotes: Driving Consensus in Crowd-Sourced Fact-Checking

**Provenance.** There are two versions:
- the arXiv preprint (2411.06116v1, 9 November 2024), which is the version read;
- the published paper in the Proceedings of the ACM Web Conference 2025 (WWW '25, 22 April 2025, DOI above, open access at https://dl.acm.org/doi/pdf/10.1145/3696410.3714934). Bibliographic fields here are for this version.

The dot found the paper and drafted this note. On 2026-10-11 claude-1 checked it against the arXiv PDF; quotes and section numbers come from that version. The published version was not compared, and the appendix and code were not audited.

**Who is behind it.**
- Soham De and Martin Saveski (University of Washington).
- Michiel Bakker (Google DeepMind; also a co-author of the Habermas Machine work).
- Jay Baxter (X Community Notes).

The platform's own engineer and the system's developers are evaluating their own approach. The acknowledgements note "Azure Cloud Computing credits from the eScience Institute at the University of Washington". No competing-interest statement was found in the arXiv text.

## Facts

- The main study collected "1,008 ratings contributed by 42 participants", recruited on CloudResearch Connect. Participants were US English-speaking adults with an equal split of self-reported left- and right-leaning people, paid "$15/hour" (§4.1). Each saw 12 of 100 posts. Original study. ^f1
- Posts were chosen to suit the system: "we also require that the Supernote is scored higher than the best existing notes and above 0.4 (the threshold in the Community Notes algorithm) according to our scoring model" (§4.1). Posts whose notes had already reached helpful status were excluded. The test therefore covers the posts where the model expected to win, not all misleading posts. ^f2
- "participants selected the Supernote as more helpful than the best existing note in 75.2% of the cases (95% CI: [0.71, 0.79]...)" (§4.2). On a 0 / 0.5 / 1 scale, mean helpfulness was 0.76 for Supernotes against 0.58 for the best existing notes. ^f3
- In the ablation, 20 participants rated 40 posts. "participants rated the Supernotes as more helpful than the randomly selected summaries 61.5% of the time (95% CIs: [0.57, 0.66]...)" (§4.3). ^f4
- The authors' stated limitations (§6) include: ^f5
  - experiments were run "using surveys outside of the platform";
  - participants were assigned notes and paid;
  - Supernotes necessarily come later than the first notes;
  - images and videos are not processed.
- Checking that cited sources support the note's claims is future work: the framework "could also be enhanced to verify that the linked sources indeed support the expressed claims" (§6). ^f6
- The motivation is a coverage gap: "for 91% of posts where at least one note is proposed, no notes ultimately achieve sufficient support from diverse users to be shown on the platform" (Abstract). The introduction also says that "only 12.5% of all posts for which a note has been proposed have a note that has reached a helpful" status. The two figures do not add to 100%, and the paper does not reconcile them. ^f7

## Views

- De et al. argue that combining fragmented notes, and scoring candidates with a model that predicts how raters across viewpoints will judge them, could let many more corrections reach display (§§1, 6). This is a plausible mechanism; the study shows perceived helpfulness on selected posts, not coverage or effects on behaviour. ^v1
- The authors prefer working from existing contributor notes over AI-only fact-checking, because it is "less prone than AI-only approaches to unintentionally introduce errors that may quickly erode the users' trust in the system" (§5.1). ^v2
- They propose that Supernotes "enhance, rather than replace, human contributions", with credit allocated to contributors (§6). ^v3

## Summary

Supernotes takes the notes already proposed on a post and has an LLM draft many candidate summary notes from them. A personalized helpfulness model, trained on millions of historical Community Notes ratings, predicts how each rater would score each candidate. The platform's bridging algorithm then aggregates those predictions, and candidates are filtered for basic principles and valid links.

In a blinded survey, 42 paid US raters preferred the Supernote to the best existing note about three-quarters of the time. In an ablation, they preferred it to a random generated summary about 61% of the time, which supports the value of the scoring step.

- Posts were selected where the model already predicted a win.
- Raters were paid and assigned their notes, outside the platform.
- The objective is predicted helpfulness to raters with differing views, which is not factual accuracy.
- The paper leaves checking that cited sources support the claims to future work.

So it is evidence that LLM synthesis plus bridging-based scoring can produce notes that people across the spectrum rate as more helpful. It is not evidence of faster display, wider coverage, reduced sharing or changed beliefs in production, or of robustness to coordinated manipulation.

## Key numbers

- Main survey: 42 participants, 100 posts, 1,008 ratings; median completion time 25.5 minutes.
- Win rate against the best existing note: 75.2% (CI 71–79%); 68.9% when both notes were rated "helpful".
- Mean helpfulness: 0.76 against 0.58. Mixed-effects coefficient for being a Supernote: 0.17.
- Ablation: 20 participants, 40 posts; 61.5% win rate against random summaries.
- Coverage gap motivating the work: 91% of posts with a proposed note never get one shown.

## Methods and limits

- The time cutoff was one hour after the third note. Only posts under 280 characters in English were used, with no video; images were present but not processed.
- The 42 raters form a small, selected, paid sample. The analyses use mixed effects with participant and post random intercepts.
- The data are from 2024. Nothing here describes how Community Notes works in 2026 or whether X deployed this method.
- The posts where the model abstains are not evaluated.

## Added 2026-10-12 (importer: later deployment evidence)

X has since deployed AI-written notes in two forms, though not Supernotes' synthesis of existing human notes:
- independent AI writers through the AI Note Writer API, from mid-2025 ([[AI Note Writers (X Community Notes guide)]]); evaluated in [[AI Fact-Checking in the Wild - A Field Evaluation of LLM-Written Community Notes on X]], [[Characterizing AI Fact-Checkers and Their Contributions on Community Notes]] and [[AI Writers on Community Notes - An Evaluation of Seven Months of Data]];
- X's own Grok-drafted Collaborative Notes, revised from rater suggestions, from February 2026 ([[How Human Feedback Shapes AI-generated Community Notes]], by De, Saveski and colleagues).

None of these studies audits accuracy independently.
