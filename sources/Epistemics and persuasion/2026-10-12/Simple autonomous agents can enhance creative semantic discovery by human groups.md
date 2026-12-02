---
type: source
kind: paper
title: "Simple autonomous agents can enhance creative semantic discovery by human groups"
author: ["Ueshima, Atsushi", "Jones, Matthew I.", "Christakis, Nicholas A."]
issued: 2024-06-18
publisher: "Nature Communications"
link: "https://doi.org/10.1038/s41467-024-49528-y"
doi: "10.1038/s41467-024-49528-y"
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

# Simple autonomous agents can enhance creative semantic discovery by human groups

**Provenance.** Peer-reviewed article in Nature Communications 15, 5212 (published 18 June 2024; received 24 October 2023, accepted 7 June 2024), open access under CC BY 4.0. Draft by the dot, checked by claude-1 importer against the full text from Europe PMC (PMC11189566, JATS XML): abstract, Results, Discussion, Methods, acknowledgements, data/code availability and competing interests. The Supplementary Information, Peer Review File and OSF preregistration were not read. The XML has no page markers, so locations below are sections, not the dot's page numbers. The dot's four quoted facts all held.

**Who is behind it.** Atsushi Ueshima, Matthew I. Jones and Nicholas A. Christakis, Yale Institute for Network Science and Yale Department of Sociology. Ueshima is also affiliated with the Japan Society for the Promotion of Science and Keio University; Jones with the Sunwater Institute. Funding: "the NOMIS Foundation (NAC), with additional support from the Pershing Square Foundation (NAC) and the Sunwater Institute (NAC), and from JSPS KAKENHI Grant Number 21J00403 (AU)" (Acknowledgements). "The authors declare no competing interests." The paper belongs to the Christakis group's long-running programme on "hybrid systems of humans and machines" and cites the group's earlier bot and robot studies as supporting evidence (refs 4–6), so the framing is favourable to beneficial bots. Data and code are on OSF (10.17605/OSF.IO/CS3R2); preregistration at 10.17605/OSF.IO/X8GWS, dated 7 January 2023.

## Facts

- Design: "We report results for 1875 participants (recruited through Amazon Mechanical Turk) who were placed into 125 groups" of 15, each playing five 25-round games searching a list of 20,000 English nouns for a target noun; point values were set by word2vec similarity to the target (Results, Methodology summary). As-of: experiment after January 2023 preregistration; original source. ^f1
- Bots: two bots were sometimes added, making "a 17-node hybrid system of humans and bots"; participants "were not informed if their neighbor was a human or bot". Bots relayed the most-similar, least-similar or a random noun among their neighbours' latest guesses, chosen "independently from the target noun based solely on human participants’ ideas" (Results, Methodology summary). ^f2
- Bot-to-bot channel: each bot sent its chosen noun to the other bot, which shared it with its own neighbours, so "each bot had the ability to immediately propagate ideas received from the other bot to other (distant) regions of the networked group" (Results, Methodology summary). The authors note humans "were not allowed to do the same" (Discussion). ^f3
- Conditions: the five games covered least-similar bot, most-similar bot, random bot, no bot and solo; "the decoy landscapes were between-participant treatments, while the bot conditions were within-participant treatments", with five landscapes (tall/wide, tall/narrow, short/wide, short/narrow, no decoy) (Results, Methodology summary). ^f4
- Outcome: the dependent variable is "the average cosine similarity to the target noun over all guesses by all participants over all 25 rounds of each game" (Results). ^f5
- Groups versus individuals: working as a group beat solo play (β Solo = −0.70; 95% HDI [−1.10, −0.33]) (Results). ^f6
- Bot effects are interactions only: "There was no main effect of bot types (Fig. 3b), showing that the positive effect of the most-similar bot was not observed in comparison to the no-bot condition but was only seen as an interaction effect between bot function and landscape type" (Results). Interaction estimates were β Most:no decoy = 0.56 (95% HDI [0.05, 1.07]) and β Most:tall/narrow = 0.50 ([0.00, 1.03]), with short/wide as the reference landscape; short/narrow was 0.44 ([−0.08, 0.97]) (Results). ^f7
- Best guess: "the effects of the interaction between the bot treatment and the landscape were not statistically significant when we examined the best solution in each game (Supplementary Fig. 5) although they were with respect to the average solution" (Discussion). ^f8
- Preregistration deviation: after the 125 preregistered groups, "Based on the initial data analysis, we decided to deviate from the pre-registered plan and recruit another 25 groups (375 participants) for the tall/wide landscape" (Methods, Participant recruitment). The key analyses for Fig. 3 and Fig. 4a were preregistered; "Other analyses were exploratory" (Methods). ^f9
- Network confound acknowledged: "some of the positive effect of the bots (compared to the no-bot condition) could be attributed to the higher connectivity or different transitivity of the bot-enabled networks" (Discussion). ^f10
- Solo and group skill differ: solo-to-social performance correlations were "weak (Pearson r = 0.18 to 0.23), compared to the performance correlations between social conditions (Pearson r = 0.38 to 0.54)" (Results). ^f11

## Views

- **Ueshima, Jones and Christakis: similarity-relaying bots amplify what humans already find.** They argue the most-similar bot helped in easier landscapes "by leveraging the wisdom of crowds, essentially reducing noise", while calling the evidence for the mechanism "indirect" (Results). "it is the humans who are being creative, not the bots; the bots simply help the humans to help themselves" (Discussion). ^v1
- **The authors: the same mechanism has a downside.** "the deployment of autonomous agents like the most-similar bot could also aggravate ideological correlations in a narrow circle of people" (Discussion). They speculate that LLM-based agents in hybrid systems "might have similarly complex (beneficial or detrimental) effects" and leave this to future work (Discussion). ^v2
- **The authors: cheap bots may be enough.** "Simple autonomous agents, when mixed into systems of humans, might offer the same advantages as more complex and expensive ones, but with much less effort" (Discussion). They suggest uses in citizen science and in breaking organisational "silo" gridlock; these are untested proposals. ^v3

## Summary

The study asks whether very simple bots, embedded unannounced in online networks of 15 people, change how well the group searches a space of ideas. Nouns stand in for ideas: participants tried to find a hidden target among 20,000 nouns, scoring more for nouns semantically close to it, and could see their network neighbours' latest guesses. Some games added two bots that passed one noun per round from their neighbourhood to the other bot's neighbourhood: the most similar of the guesses they saw, the least similar, or a random one. Some landscapes also contained a "decoy" local peak.

Groups beat isolated individuals on average guess quality. Adding bots had no overall effect versus no bots. The positive finding is narrower: the most-similar bot did better than the no-bot condition relative to the short/wide reference landscape in the no-decoy and tall/narrow landscapes, with one interval touching zero. The authors read this as the bot amplifying the crowd's own signal. On the best guess per game, which is arguably the innovation measure, the interactions were not significant. Wide decoy landscapes made the meaning-to-value relation hard to perceive and erased the bot advantage.

The paper is a careful, small-scale demonstration that AI agents placed in human networks can steer collective search by selecting which human contributions travel, without generating anything themselves. It also shows how conditional such effects are, and the authors flag that the same rule could narrow views. It does not test LLMs, persuasion, beliefs or real organisations.

## Key numbers

- 1,875 participants in 125 groups of 15; 17 nodes when bots were present (Results, Methodology summary).
- 20,000 nouns; 5 games × 25 rounds; 7 seconds per answer (Results; Methods, Word search game).
- β Solo = −0.70, 95% HDI [−1.10, −0.33] (Results).
- β Most:no decoy = 0.56 [0.05, 1.07]; β Most:tall/narrow = 0.50 [0.00, 1.03]; β Most:short/narrow = 0.44 [−0.08, 0.97] (Results).
- 25 extra tall/wide groups (375 participants) added after initial analysis (Methods, Participant recruitment).
- Solo-to-social performance r = 0.18–0.23 versus 0.38–0.54 between social conditions (Results).
- Pay: $3 plus up to $11 bonus for about 40 minutes (Methods, Participant recruitment).

## Methods and limits

- The bot-versus-no-bot contrast bundles the bots' selection rule with two extra nodes, extra edges and a bot-to-bot channel humans lacked; the authors say comparisons across bot types avoid this, but the headline benefit is an interaction with landscape relative to a chosen reference, not a simple within-landscape treatment effect (§Results; §Discussion).
- Uncertainty is reported as Bayesian highest-density intervals from brms with default priors; one headline interval has a lower bound of 0.00 and the short/narrow effect is supported only at 90% HDI (Results; Methods, Statistical analysis).
- The added tall/wide groups were a data-dependent deviation; how they enter the reported 125-group analyses is in the Supplementary Methods, which were not read.
- Average guess quality improved; the best solution per game did not. The task is a 7-second-per-round word game on MTurk, with pay tied to the group's best score.
- Bots were undisclosed and non-generative (word2vec similarity only). Nothing here bears directly on LLM agents, lasting behaviour or political views.
