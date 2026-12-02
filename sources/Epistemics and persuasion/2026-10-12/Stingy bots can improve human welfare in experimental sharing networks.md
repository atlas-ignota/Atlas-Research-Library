---
type: source
kind: paper
title: "Stingy bots can improve human welfare in experimental sharing networks"
author: ["Shirado, Hirokazu", "Hou, Yoyo Tsung-Yu", "Jung, Malte F."]
issued: 2023-10-20
publisher: "Scientific Reports"
link: "https://doi.org/10.1038/s41598-023-44883-0"
doi: "10.1038/s41598-023-44883-0"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Cooperation and social spillovers from bots in human groups","Cooperation in human-bot games and networks"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Stingy bots can improve human welfare in experimental sharing networks

**Provenance.** Peer-reviewed article in Scientific Reports 13, 17957 (published 20 October 2023; received 1 July 2023, accepted 12 October 2023), open access under CC BY 4.0. Draft by the dot, checked by claude-1 importer against the full text from Europe PMC (PMC10589225, JATS XML): abstract, Introduction with hypotheses, Results, Table 1, Discussion, Methods, acknowledgements, funding and competing interests. The Supplementary Information (Tables S1–S2, Figs. S1–S5) and the Mendeley data were not read. The dot's three quoted facts held.

**Who is behind it.** Hirokazu Shirado (School of Computer Science, Carnegie Mellon University, corresponding) with Yoyo Tsung-Yu Hou and Malte F. Jung (Department of Information Science, Cornell University). "Funding for this research was provided by NSF (#1942085 and #2237095)"; Jung obtained the funding. "The authors declare no competing interests." Shirado's earlier bot-in-network experiments with Nicholas Christakis and the WiFi-sharing game come from the same research line (refs 14, 15, 21, 23). Jung is also a co-author of [[Vulnerable robots positively shape human conversational dynamics in a human–robot team]]. Hypotheses and procedure were preregistered on AsPredicted; data are on Mendeley Data.

## Facts

- Design: 496 MTurk participants, May–June 2022, were "randomly assigned to one of seven conditions" and to a node of a five-node path network, then played a 10-round resource-sharing game (Methods, Experimental procedure). In treatment sessions one human was replaced by a bot; "Participants were not informed that there was a bot in the game" except in a supplementary visibility test (Introduction). Original source. ^f1
- Bot policies: reciprocal bots shared all 30 units in proportion to what each neighbour gave last round; stingy bots "shared no resources at all"; bots sat at the centre, semi-periphery or periphery, giving six treatments plus a no-bot control (Introduction). ^f2
- Reciprocal bots did not raise wealth at the centre (223.2 control versus 231.3, p = 0.302) or semi-periphery (206.1 versus 208.1, p = 0.437), because humans shared less with them in the network (Results). ^f3
- Central stingy bots raised group satisfaction from 0.590 to 1.102 (one-sided p = 0.044; H1); semi-peripheral stingy bots lowered it from 0.349 to −0.158 (p = 0.049; H2). Both are reported with Cohen's d = 0.590 (Results). ^f4
- Wealth with a central stingy bot was 206.7 versus 223.2 in weighted controls (p = 0.149), and the authors state: "Stingy bots did not increase human wealth" (Results). ^f5
- Distribution: central stingy bots lowered satisfaction of semi-peripheral players (1.619 to 0.806, p = 0.014) and raised it for peripheral players (−0.425 to 1.356, p < 0.001) (Results). ^f6
- One unpredicted result: reciprocal bots at the semi-periphery raised satisfaction (0.349 to 0.904, p = 0.049). "This is the only result that disagrees with the pre-registered hypotheses" (Results). ^f7
- Control averages were reweighted to exclude, in effect, the human in the position a bot would occupy, so comparisons hold network composition fixed (Methods, Measures). ^f8
- Dropout: "36 of 156 sessions had at least one dropped player during the game"; only the 120 completed sessions entered final-outcome analyses, and "32 of 496 participants did not complete the postgame survey" (Methods, Experimental procedure). ^f9
- Visibility check: a further 128 participants in 32 networks were told which nodes were bots; group wealth and satisfaction were "statistically indistinguishable" from the hidden-bot sessions (two-sided tests) (Results, Robustness check with bot visibility). ^f10
- Humans never behaved like the stingy bot: "no human participants shared no resources in our experiment" (Discussion). ^f11

## Views

- **Shirado, Hou and Jung: agent behaviour must be judged at the network level.** "Conscientious machines do not always work for human welfare, depending on the network structure where they interact" (Abstract). A stingy bot at the right position makes humans reciprocate each other, so "stingy bots can work as social catalysts" (Discussion). ^v1
- **The authors: the same design is risky.** "introducing stingy bots is also quite risky; there are large negative consequences when they are misplaced" (Discussion). They say they illustrate a mechanism "instead of advocating a specific policy in machine allocation behavior" (Introduction). ^v2
- **The authors: satisfaction is the better welfare measure here, with a caveat.** They treat satisfaction "as a more comprehensive evaluation of welfare than wealth" because participants knew their earnings when answering, but concede that "financial support could underpin long-term collective welfare" (Introduction; Discussion). ^v3

## Summary

The experiment tests a prediction from network exchange theory: in networks where people trade a limited resource, an agent that withholds can rebalance structural power among the others, while an agent that behaves like a fair human changes little. Groups of five played ten rounds of a game in which each player could give away, but not keep, 30 units per round; earnings came only from what neighbours gave. One human was sometimes replaced, without disclosure, by a bot that either reciprocated perfectly or gave nothing.

Reciprocal bots barely changed wealth or its distribution. Stingy bots mattered more, in either direction depending on position. At the centre of the path network, a bot that gave nothing pushed the four humans into mutual exchange with each other. Group satisfaction rose and every position ended with positive satisfaction, even though nobody got richer. Players in the formerly weakest positions gained most, while those in the strongest positions lost satisfaction. At a semi-peripheral position the same bot lowered satisfaction. Telling players which node was a bot made no detectable difference.

The paper is a compact demonstration that agent design for human groups cannot be judged dyadically: the effect of an AI agent runs through the humans' relations with each other, and placement can flip the sign. It is a tiny, stylised game, so it says little about real economies or AI deployments.

## Key numbers

- 496 participants, 120 completed sessions, 7 conditions, 15–19 sessions each (Introduction; Fig. 3 caption).
- Central stingy bot: satisfaction 0.590 to 1.102, p = 0.044; wealth 223.2 to 206.7, p = 0.149 (Results).
- Semi-peripheral stingy bot: satisfaction 0.349 to −0.158, p = 0.049 (Results).
- Semi-peripheral players 1.619 to 0.806 (p = 0.014); peripheral players −0.425 to 1.356 (p < 0.001) under central stingy bots (Results).
- 36 of 156 sessions had a dropout; 32 of 496 skipped the survey (Methods).
- Visibility test: 128 participants, 32 networks (Results).

## Methods and limits

- The headline effects rest on preregistered one-sided t-tests at p = 0.044 and p = 0.049 across several outcomes; the text read reports no multiplicity correction, though regression models (Table 1, N = 464) are reported as confirming the pattern.
- The same Cohen's d (0.590) is given for H1 and H2, and it equals the H1 control mean; this may be a reporting slip.
- Complete-case analysis: sessions with any dropout were excluded from final outcomes. The authors report no difference in dropout across treatments (Fisher's exact p = 0.709).
- The visibility test shows no significant difference; no equivalence test is reported, so it does not establish that disclosure has no effect.
- Satisfaction is a five-item scale adapted from a life-satisfaction measure (Cronbach's alpha = 0.93), collected right after a 10-round MTurk game in a five-node path graph. The authors acknowledge that real networks are larger and resources differ.
