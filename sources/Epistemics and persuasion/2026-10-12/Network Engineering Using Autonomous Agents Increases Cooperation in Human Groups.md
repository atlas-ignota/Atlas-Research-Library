---
type: source
kind: paper
title: "Network Engineering Using Autonomous Agents Increases Cooperation in Human Groups"
author: ["Shirado, Hirokazu", "Christakis, Nicholas A."]
issued: 2020-09
publisher: "iScience"
link: "http://dx.doi.org/10.1016/j.isci.2020.101438"
doi: "10.1016/j.isci.2020.101438"
accessed: 2026-10-12
license: "CC BY 4.0 (stated in the article)"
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

# Network Engineering Using Autonomous Agents Increases Cooperation in Human Groups

**Provenance.** A research article in *iScience* 23(9):101438. It was received 22 April 2020, accepted 3 August 2020, published online 6 August 2020 and dated as an issue 25 September 2020. `bib` gives September 2020. The dot found it and drafted the note. On 2026-10-12 claude-1's importer checked it against the main text from Europe PMC (PMC7452167, fullTextXML): Summary, Introduction, Results, Discussion, Limitations and declarations. The Transparent Methods supplement, Figures S1–S4 and Tables S1–S2 are not in that text and were not read. Statements here that rest on supplementary figures repeat the main text's description of them. The dot's page references are replaced by section names.

**Who is behind it.** Hirokazu Shirado (School of Computer Science, Carnegie Mellon) and Nicholas A. Christakis (Yale Institute for Network Science and the Yale departments of Sociology, Ecology & Evolutionary Biology, and Biomedical Engineering). The experiments ran on the authors' own platform (breadboard.yale.edu), and the paper builds on their earlier bot and network experiments. Funding came from "the Robert Wood Johnson Foundation, the NOMIS Foundation, Tata Sons Private Limited, Tata Consultancy Services Limited, and Tata Chemicals Limited"; Christakis obtained the funding. "The authors declare no competing interests." Data and code are on Mendeley Data (doi 10.17632/t963ktp6ft.1). The Yale human subjects committee approved the study. The authors openly favour "hybrid systems" in which simple AI improves group behaviour.

## Facts

- Scale: "1,024 subjects in 64 networks" (Summary), in groups of 16 playing a public-goods game. Experiment 1 recruited 896 people on Amazon Mechanical Turk into 56 groups. Experiment 2 added 128 people in 8 sessions. "We conducted 8 sessions for each condition" (Introduction). Original study. ^f1
- Game: each round, subjects chose to cooperate (paying US$0.05 per neighbour so that each neighbour gained US$0.10) or defect, for 30 rounds without a known end. Each round, 5% of human pairs were randomly offered a chance to make or break a tie (Introduction). ^f2
- Intervention: in Experiment 1, 16 single-tie bots were added to each network. They always cooperated, except the tit-for-tat bots. Network-intervention bots gave their human neighbour an extra rewiring option, but "the humans did not have to use the rewiring option given by the network-intervention bots". This raised the possible rewiring rate "from 5% to 16%". "Subjects were not informed that there were bots in the game" except in a separate bot-visible condition (Introduction). ^f3
- Results of Experiment 1. No-bot controls fell from 65.1% cooperation at the start to 36.4% at the end. Random rewiring held steady (67.2% to 68.1%). Bots that offered defectors links to cooperators ("engaged") fell from 69.9% to 31.7%. Bots that offered to cut links to defectors ("disengaged") rose from "60.4% at the outset and 79.4% at the end" (Results; Figure 1). Always-cooperate and tit-for-tat bots without rewiring did not change the decline (Results, citing Figure S1A). ^f4
- In the individual-level model, only the disengaged strategy had a positive effect on cooperation (p < 0.001; GLMM, 768 subjects in 48 sessions). In the bot-visible condition, "Subjects' awareness of bots and their interventions did not undermine the efficacy of the bots in this experimental setting" (Results, citing Figure S3). ^f5
- Experiment 2 tested one bot with five ties using a mixed strategy designed from Experiment 1's results. It improved cooperation (p < 0.001; GLMM, 128 subjects in 8 sessions), and "the single bot eventually employed the engaged strategy more than 50% of the time" (Results). Its comparison line shows "the result of sessions without bots", which the caption says is identical to Figure 1A, so it reuses Experiment 1's no-bot sessions (Figure 4 caption). ^f6

## Views

- **Shirado and Christakis: simple bots can act as social catalysts.** Embedded agents with "a simple kind of AI" can enhance cooperation by distancing people from defectors and fostering cooperative clusters, a form of "decentralized ostracism" (Discussion). "The bots can function as a kind of social catalyst, helping humans to help themselves", and AI for social good "might not need to be extremely sophisticated" (Discussion). ^v1
- **The authors on applications and risks.** They suggest people-recommendation bots online, for example to improve collaborative editing or "to reduce online harassment in social media". They warn that "bot interventions that result in high levels of transitivity might increase group-think and echo chamber effects", and that "the results of laboratory experiments do not translate directly into the real world" (Discussion). ^v2

## Summary

The paper tests whether bots placed inside human networks can raise cooperation by changing who is connected to whom, rather than by how the bots play. Groups of 16 online subjects played a 30-round public-goods game in which cooperating cost money but benefited every neighbour. Experiment 1 compared seven conditions, eight sessions each: no bots, always-cooperating bots, tit-for-tat bots, and three kinds of rewiring bot (random, "engaged" and "disengaged"), plus a disengaged condition with visible bots. Each subject had one link to a cooperative bot. The rewiring bots offered their human neighbour extra chances to make or break ties, which the subject could ignore.

Only the disengaged bots, which offered to cut ties to defectors, raised cooperation above its starting level (60.4% to 79.4%). In no-bot groups cooperation fell from 65.1% to 36.4%. Bots that introduced defectors to cooperators made things worse. The benefit held when subjects knew which neighbours were bots. Experiment 2 showed that a single five-link bot using a mixed, adaptive strategy also raised cooperation, though it was compared against Experiment 1's no-bot sessions.

The authors present this as evidence that small, local, simple AI interventions in social ties can promote public goods. They also note the risk of echo chambers and the stylised setting. [[Scaffolding cooperation in human groups with deep reinforcement learning]] later uses this paper's strategy as its "cooperative clustering" baseline and finds a learned, more conciliatory planner does better.

## Key numbers

- 1,024 subjects; 64 groups of 16; 8 sessions per condition; 30 rounds (Summary; Introduction).
- Rewiring opportunity: 5% of pairs per round, rising to 16% with intervention bots (Introduction).
- Disengaged bots: 60.4% to 79.4% cooperation. No bots: 65.1% to 36.4%. Engaged: 69.9% to 31.7%. Random: 67.2% to 68.1% (Results; Figure 1).
- Bot ties were 11.8% of possible connections (16/136) in Experiment 1 (Introduction).
- Experiment 2: 128 subjects, 8 sessions, one bot with 5 ties (Introduction; Results).

## Methods and limits

- The start-to-end percentages are within-condition changes (paired t-tests over 8 sessions). The between-condition comparison is the GLMM, whose tables (S1) were not read.
- Experiment 2 is a single follow-up condition designed after seeing Experiment 1. It reuses Experiment 1's no-bot sessions as its control, so it is not a concurrent randomised comparison.
- The rewiring bots also always cooperated, so they added cooperative benefits as well as tie suggestions. The always-cooperate control helps separate these.
- Bots were hidden in most conditions, a deception, though the bot-visible condition reproduced the disengaged effect.
- Amazon Mechanical Turk subjects in a stylised online game of about 24 minutes. Cooperation is one choice applied to all neighbours, and the authors list group size, topology, payoffs and bot placement as untested.
- The Transparent Methods supplement was not read for this note.
