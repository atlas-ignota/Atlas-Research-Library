---
type: source
kind: paper
title: "AI Fact-Checking in the Wild: A Field Evaluation of LLM-Written Community Notes on X"
author: ["Li, Haiwen", "Bakker, Michiel A."]
issued: 2026-04-03
publisher: "arXiv"
link: "http://arxiv.org/abs/2604.02592"
arxiv: "2604.02592"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["AI-written Community Notes"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5; full-text pass by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# AI Fact-Checking in the Wild: A Field Evaluation of LLM-Written Community Notes on X

**Provenance.** An arXiv preprint in three versions: v1 (3 April 2026), v2 (13 April 2026) and v3 (19 August 2026). Bibliographic fields are for v1; quotes and section numbers come from v3, the version read. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole v3 PDF (main text, Supplementary Information A–D and prompts) and checked every quote. The released code and prompts repository was not examined. Full text: AI Fact-Checking in the Wild - A Field Evaluation of LLM-Written Community Notes on X - Full text. On 2026-10-12 the full-text pass corrected the f8 quote from SI B.3 to read "non-significant" rather than "nonsignificant", as in the arXiv HTML of v3 (the PDF text extraction had dropped a line-end hyphen).

**Who is behind it.**
- Haiwen Li and Michiel A. Bakker (Massachusetts Institute of Technology). Bakker co-authored [[Supernotes - Driving Consensus in Crowd-Sourced Fact-Checking]] and, with Li, the 2025 paper "Scaling human judgment in community notes with LLMs" (Journal of Online Trust and Safety), which proposes this human–AI arrangement. The authors therefore favour the approach they test.
- The authors built, deployed and "refined iteratively over a month" the writer they evaluate. This is developers grading their own system.
- The acknowledgements thank Brad Miller, Jay Baxter and Keith Coleman "for valuable discussions on Community Notes and AI fact-checking". Baxter is identified as X Community Notes staff in the Supernotes paper; Miller and Coleman commit to X's Community Notes documentation repository. So the platform's team was consulted.
- No funding statement and no competing-interest statement appear in the PDF. The authors disclose using AI for code, debugging and draft feedback.

## Facts

- Deployment and sample: "Over a three-month deployment period (November 1, 2025 to January 31, 2026), our LLM writer published 1,614 notes on 1,597 unique tweets, which we compared against 1,332 human-written notes on the same tweets, drawing on 108,169 ratings from 42,521 Community Notes raters" (§1). Notes from other AI writers and media notes are excluded, and only raters with a valid rater factor are kept (§4.1). The sample size "was determined by the available budget for LLM API usage" (§4.1, note 4). Original data from the public Community Notes releases. ^f1
- Pipeline: "we use Grok-4-fast with web search and X search capabilities to conduct information research", then GPT-5-mini decides whether to write and drafts the note. Drafts pass URL-validity, length and platform ClaimOpinion checks (§4.3). Triage skipped many posts: "A note may not be written if the post is unlikely to be perceived as misleading (29.0% of all retrieved posts) or if there is insufficient evidence (6.9%)" (§4.3). One curated pipeline, not generic LLM output. ^f2
- Timing disadvantage: "The platform policy made posts available for LLM writers only after enough users have flagged the posts as potentially misleading, while human writers could propose notes whenever they notice misleading posts. Among the 814 tweets receiving both note types in our data, 66.0% of human notes were created before the LLM notes" (§2.1). Median ratings per note were 22 for LLM notes and 51 for human notes. As of the November 2025 – January 2026 window. ^f3
- Actual display outcomes, full sample: LLM notes "have a lower CRH rate (13.07% vs. 18.02%)" and "a lower rate of reaching Currently Rated Not Helpful status (1.12% vs. 4.13%)" (§2.3). Among notes that reached Currently Rated Helpful, "human notes reached that status faster (median: 5.90 hours vs. 7.38 hours for LLM notes; Mann–Whitney U = 27,979, p = 0.054)" (SI B.1). The paper does not state the start point of this clock. ^f4
- Rating-level result: the authors "coded these responses numerically as 1.0, 0.5, and 0.0" for Helpful, Somewhat Helpful and Not Helpful (§2.2). "LLM notes receive significantly more positive ratings at the center of the ideology spectrum (AI coefficient = 0.104, p < 0.001)", which the authors gloss as "approximately a 10-percentage-point increase" (§2.2, Table 1). The coefficient is on the 0–1 score scale, so "Somewhat Helpful" counts as half. ^f5
- Common-rater result: restricting to raters who rated every note on a post "yields a subset of 13,721 ratings across 1,674 notes on 663 tweets". There, "LLM notes achieve significantly higher helpfulness scores than human notes (mean: 0.21 vs. 0.18; AI coefficient = 0.019, z = 2.944, adj. p = 0.010)". Recomputed CRH rates were 2.40% against 1.89%, "though these differences are not statistically significant" (§2.3). These are recomputed analytical outcomes, not notes actually shown. ^f6
- Pairwise comparisons: among raters who rated both note types on a post, "71.0% were ties, 15.8% were LLM wins, and 13.2% were human wins"; the LLM note won 54.4% of non-tied comparisons (SI A.1). Comparing platform helpfulness scores within posts, "The LLM writer has a win rate of 52.3% (95% CI [49.2, 55.3])"; weighting each post equally, "The post-weighted LLM win rate was 46.4% (95% CI [42.8, 50.1])" (SI B.4). ^f7
- Creation-time matching: "matching rates are low (6.3%, 11.8%, and 15.9%, respectively)" for ±30/60/90-minute windows. Within ±60 minutes, "the CRH gap is narrow and non-significant (LLM = 21.58% vs. human = 22.79%; AI coef. = −0.019, z = −0.610, p = 0.542)", and "LLM notes reach CRH status faster (median = 4.61 hours vs. 5.55 hours)" (SI B.3). ^f8
- Rater tags: "LLM notes were more likely to be tagged as not needed (36.6% versus 25.7%; t = 7.40, p < 0.001), a pattern that often occurred when the LLM writer interpreted a post too literally and treated jokes, satire, or expressions of personal opinion as misleading claims requiring correction" (§2.5). The "Incorrect" tag did not differ significantly: 24.0% against 22.6% in the matched-tweet columns, p = 0.32 (Table 4). Tag rates are shares of eligible ratings, not of notes. ^f9
- Sources: "MBFC matched 1,411 of the 2,436 URLs cited by LLM notes (57.9%) and 629 of the 1,637 URLs cited by human notes (38.4%)". Matched LLM-cited domains scored higher on factual reporting (3.478 against 3.207 on a 0–5 scale) (§2.4). Domain ratings do not check that a cited page supports the note. ^f10
- Benchmark against individual humans: "Our LLM writer achieves a CRH rate of 13.07%, outranking 84.7% of human writers on CRH rate (78.4% among human writers who have written at least 30 notes)" (SI B.1). ^f11
- Ecosystem context, repeating another source: "AI community notes now constitute a substantial share of notes on the platform and are produced by a small number of operators (Mantzarlis, 2026)" (§3). The source cited is an Indicator article of May 2026, not read here. ^f12

## Views

- **Li and Bakker: LLM notes are broadly acceptable and better on the underlying quality signal.** "Our field deployment provides proof-of-concept evidence that LLM-generated Community Notes can achieve broad cross-ideological acceptance in a live platform environment", and "the core quality signal favors LLM notes, while timing-induced exposure effects obscure this signal in aggregated platform metrics" (§3). The reasoning rests on the rating-level model and the common-rater analysis. They caution that "our results reflect the performance of a single LLM writer pipeline" (§3). ^v1
- **Li and Bakker: complement, not replacement.** "Platforms and researchers designing AI-augmented fact-checking systems should consider how to harness this complementarity that enhances overall note quality rather than treating AI deployment as a replacement for human community participation" (§3). They see LLMs as better at synthesising widely available information, and humans as better at novel, niche, fast-moving and culturally loaded cases. ^v2
- **Li and Bakker: where the writer is strong and weak.** The topic pattern suggests "the LLM writer is more effective at fact-checking claims in domains with well-established authoritative sources and clear factual grounding" (§2.2). The advantage is minimal on AI-generated content, and they suggest adding reverse image search or SynthID to future pipelines (§3). Exploratory subgroup analysis. ^v3

## Summary

Li and Bakker built an LLM note writer, ran it through X's AI Note Writer API for three months, and compared its notes with human notes on the same posts using the public Community Notes data. It is the first published field evaluation of an AI writer on a live platform, and it is evaluated by its own developers.

The headline depends on the outcome chosen. On what actually happened, the AI notes were shown less often than human notes (13.1% against 18.0% reaching Helpful) and, when shown, reached that status later. On individual ratings, the AI notes did better across the political spectrum, and on recomputed scores among raters who saw all notes on a post they did slightly better. The authors explain the gap by timing: the API releases a post to AI writers only after users request a note, so human notes usually come first and collect more ratings, and the scoring algorithm shrinks low-rating notes toward zero. Matching notes written within an hour of each other removes most of the display gap, but on small, selected samples.

For the library's open question on deployed AI notes:
- Accuracy: not measured independently. The study measures perceived helpfulness and display status; the "Incorrect" tag rate did not differ significantly between AI and human notes.
- Coverage: one writer on 1,597 posts. About half of those posts (783) had no human note.
- Time to display: among notes that reached Helpful, median 7.4 hours for AI and 5.9 for human notes; within one-hour matched pairs, 4.6 against 5.6 hours.

The main failure mode was over-correction: raters often said the AI note was not needed, typically because the writer took jokes or opinion literally.

## Key numbers

- 1,614 AI notes on 1,597 posts; 1,332 human notes; 108,169 ratings from 42,521 raters (§1).
- Human note first on 66.0% of the 814 shared posts; median ratings 22 (AI) against 51 (human) (§2.1).
- Currently Rated Helpful: 13.07% (AI) against 18.02% (human); Not Helpful 1.12% against 4.13% (§2.3; Table S5).
- Median time to Helpful among Helpful notes: 7.38 hours (AI) against 5.90 hours (human), p = 0.054 (SI B.1).
- Rating-level AI coefficient 0.104 on a 0–1 scale (Table 1); common-rater coefficient 0.019, adjusted p = 0.010 (§2.3).
- Within-rater pairs: 71.0% ties; AI wins 54.4% of non-ties (SI A.1). Within-post score pairs: 52.3% unweighted, 46.4% post-weighted (SI B.4).
- "Not needed" tag 36.6% against 25.7% (§2.5, Table 4).
- Writer skipped 29.0% of retrieved posts as not misleading and 6.9% for lack of evidence (§4.3).

## Methods and limits

- One writer, designed and tuned by the evaluators; neither authorship nor exposure was randomised. Other AI writers are excluded.
- The outcomes are rater judgments and the platform's bridging score, not checked accuracy. No independent fact audit and no measure of effects on sharing or belief.
- The common-rater subset is small (13,721 of 108,169 ratings), and the order in which raters saw notes is unknown, so cross-note learning cannot be ruled out (§2.1).
- The post-weighted within-post win rate (46.4%) points the other way from the unweighted one (52.3%); the authors report both.
- The time-to-Helpful comparison covers only notes that reached Helpful, and the paper does not say whether the clock starts at the post or at the note.
- English posts only during the study window (SI C.1); results describe November 2025 – January 2026 platform rules, which have since changed (see [[AI Note Writers (X Community Notes guide)]]).
