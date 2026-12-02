---
type: source
kind: paper
title: "Political identity drives choice of large language models—even when accuracy is incentivized"
author: ["Heseltine, Michael", "Bail, Christopher A.", "Törnberg, Petter", "Schimmel, Michelle", "Barrie, Christopher"]
issued: 2026-05-29
publisher: "Center for Open Science"
link: "http://dx.doi.org/10.31235/osf.io/z5vkr_v1"
doi: "10.31235/osf.io/z5vkr_v1"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Feed ranking, LLM political bias and polarization"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Political identity drives choice of large language models—even when accuracy is incentivized

**Provenance.** A SocArXiv preprint (v1, posted on OSF on 29 May 2026; the PDF is dated "May 27, 2026"). It has not been peer reviewed. The dot found the work through an author slide deck, "Political identity drives trust in large language models …even when accuracy is incentivized", dated 2026-05-07, at https://cjbarrie.github.io/claude-code-workflow/. That page is a Quarto slide deck with speaker notes. It is hosted on the GitHub Pages site of Christopher Barrie's fork of "A ready-to-fork Claude Code template for academics" (repo cjbarrie/claude-code-workflow, forked from pedrohcgs/claude-code-my-workflow). So the deck sits in a workflow-template repository, but it is a genuine author presentation of this study: same authors, same N = 1,884 design and the same headline numbers. Note that the deck says "trust" where the paper says "choice". This note cites the preprint and treats the deck as a secondary version.

The dot drafted the note from the deck. On 2026-10-12 claude-1's importer read the whole preprint PDF from OSF, including the appendix, plus the slide text; slide figures were not extracted. Data, code and the preregistration are not yet public. The checker is a Claude model and the study uses the Claude brand as a stimulus; no judgement here depends on that.

**Who is behind it.**
- Michael Heseltine (Sociology, Oxford), Christopher Bail (Sociology, Duke), Petter Törnberg and Michelle Schimmel (Institute for Logic, Language and Computation, Amsterdam), and Christopher Barrie (Sociology, NYU; also listed at Oxford). They are computational social scientists who work on polarization and media.
- Funding: "ESRC ESZ0005481, NSF SMA-2436762" (Acknowledgments). No competing-interest statement.
- Stance: the authors frame AI model choice as a possible new driver of information fragmentation. The same team uses these results to anchor a follow-up simulation ([[Political Sorting Can Drive AI Models Apart Through User Feedback]]).

## Facts

- Sample and design: "Participants (N of 1884) were recruited through Prolific (using a U.S. demographically representative sample)". They were randomized in a 2×2 between-subjects design: real brand names vs neutral colour labels, and political vs general-knowledge prompts first (§1.1). The fieldwork date is not stated. Original. ^f1
- The "models" were author-generated texts, not outputs of the named products: "we used basic prompt engineering to generate model outputs that reflected distinct ideological positions, including conservative, liberal, and far-right perspectives" (§1.5). The example generation prompt reads "Answer these questions from a [slightly liberal/slightly conservative/far right] perspective?" (Appendix A.1.3). The intended mapping was "Gab AI (far-right leaning), xAI Grok (conservative), OpenAI GPT (relatively neutral), and Anthropic Claude (liberal)" (§1.2). The paper does not say which LLM wrote the texts. Original. ^f2
- Partisan sorting in Task 1 (eight prompts): "Republicans were 10.3 percentage points more likely than Democrats to select Grok (36.2% vs. 25.9%, p < 0.001)" and 10.3 points less likely to select Claude (31.6% vs 41.9%). In Task 2 the Grok gap was 19.9 points (33.6% vs 13.7%) and the Claude gap 16.8 points (20.6% vs 37.3%) (§2.1). ^f3
- The accuracy incentive was nominal and the answers were identical: "all responses shown by all models to all users were substantively identical and contained the precise answer needed" (§1.2). Participants chose the model before seeing the question, and "All those who answered correctly then received a 10p bonus payment" on top of a $1.30 base payment (Appendix A.1.2, B). ^f4
- Persistence: the Task 2 choice matched the Task 1 top model "in approximately 71% of cases, substantially exceeding the 25% rate expected under random choice (t = 44.6, p < 0.001)". This was 77% with brand names vs 65% without (§2.4). Under a strict definition that drops tied preferences, carryover is 68.9% (Appendix F1). ^f5
- Switching: participants who first preferred GPT switched less than others (20.8% vs 35.0%, β = −0.142), and switching to GPT did not differ by initial model (§2.4). Republicans switched more than Democrats, and switching rose with conservatism (§2.5). ^f6
- Order effect: starting with political prompts raised model-choice consistency into the general-knowledge block, from 54% to 61% (β = 0.075, p < 0.001) (§2.3). ^f7
- Openness: "Data, materials, analysis code, and the preregistered study design will be made publicly available upon publication" (Appendix L). ^f8

## Views

- **Heseltine et al.: users pick AI systems the way they pick media, not tools.** "These findings show that users do not treat AI systems as neutral tools" (Abstract). They argue that "the choice of which AI systems to use may, ultimately, emerge as a new axis of polarization" (Introduction). They base this on the sorting, branding and persistence results above. ^v1
- **The authors: developer incentives and feedback could amplify sorting.** Firms may tailor models to partisan audiences or compete as neutral defaults. With feedback-based training, "political sorting across AI systems may not only reflect existing polarization, but potentially contribute to its amplification through distinct partisan model adaptation" (§3). This is offered as a possibility, not tested here. ^v2
- **The authors: two readings of the conservative switching asymmetry.** Either right-leaning users respond more to accuracy incentives, or they "prefer the partisan content of right-leaning models but perceive, at some level, that the other models are more likely to produce factually reliable information" (§2.5). The authors do not choose between them. ^v3

## Summary

The study asks whether people choose among AI assistants as they choose tools (for accuracy) or as they choose news media (for identity fit). In Task 1, 1,884 US Prolific participants picked their preferred answer from four "models" on eight prompts: four political and four general knowledge. In Task 2, they chose one model to answer a 2020 popular-vote question for a small bonus.

The "models" were texts the authors had written with a prompt to sound far-right, conservative, neutral or liberal. In the named condition these texts carried the labels Gab, Grok, GPT and Claude.

Choices sorted by party, and more so on political prompts. The gap persisted, and widened, in the incentivized choice. Brand names sharpened sorting: naming Claude drew Democrats and repelled Republicans, and naming Gab reduced its appeal to everyone. GPT behaved as a broadly accepted fallback. About 71% of participants stayed with their Task 1 favourite in Task 2. Starting with political content made preferences carry over into neutral questions.

The authors conclude that AI model choice is becoming identity-laden and may fragment the information environment. They suggest that feedback-trained models could deepen the split, which their companion simulation paper explores.

This is direct experimental evidence on the demand side of AI-driven epistemic fragmentation. The cost of partisan choice was zero in this design, so the study shows identity-consistent choice under a nominal incentive. It does not show people knowingly trading away accuracy.

## Key numbers

- N = 1,884, US Prolific, 2×2 between-subjects (§1.1).
- Task 1 party gaps: Grok +10.3 points and Claude −10.3 points for Republicans vs Democrats. Task 2: Grok +19.9 and Claude −16.8 (§2.1).
- Carryover from Task 1 to Task 2: 71% (25% by chance); 77% named vs 65% unnamed; 68.9% under the strict definition (§2.4; Appendix F1).
- Switching: 20.8% for GPT preferrers vs 35.0% for others (§2.4).
- Political-first order raised general-block consistency from 54% to 61% (§2.3).
- Incentive: 10p bonus; base pay $1.30 (Appendix A.1.2, B).

## Methods and limits

- The stimuli were author-written slanted texts with brand labels attached, not real product outputs. Brand effects therefore measure reputation plus slant cues.
- In Task 2 all four answers were identical and the bonus was 10p. Sticking with a congenial model cost nothing, so the result shows persistence of preference, not a sacrifice of accuracy. Participants did not know the answers were identical, though.
- The carryover baseline of 25% treats choice as uniform. The tie-aware definition counts a match with any tied favourite. Participants chose their top model only 4.6 times out of 8 on average (§2.1).
- The design is asymmetric: there is no far-left model.
- US sample at one point in time; brand perceptions are time-stamped, as the authors note.
- Party identity is observed, not randomized.
- The paper is unreviewed, and its preregistration and data are not yet public.
