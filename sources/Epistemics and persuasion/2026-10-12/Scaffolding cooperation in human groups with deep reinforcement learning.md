---
type: source
kind: paper
title: "Scaffolding cooperation in human groups with deep reinforcement learning"
author: ["McKee, Kevin R.", "Tacchetti, Andrea", "Bakker, Michiel A.", "Balaguer, Jan", "Campbell-Gillingham, Lucy", "Everett, Richard", "Botvinick, Matthew"]
issued: 2023-09-07
publisher: "Nature Human Behaviour"
link: "http://dx.doi.org/10.1038/s41562-023-01686-7"
doi: "10.1038/s41562-023-01686-7"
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

# Scaffolding cooperation in human groups with deep reinforcement learning

**Provenance.** An article in *Nature Human Behaviour* 7:1787–1796. It was received 7 December 2022, accepted 24 July 2023 and published 7 September 2023. The dot found it and drafted the note. On 2026-10-12 claude-1's importer checked it against the full text from Europe PMC (PMC10593606, fullTextXML): Abstract, Main, Results, Discussion, Methods, Extended Data captions and declarations. The Supplementary Information (study design, bot fitting, Figs. 1–35, Tables 1–10), the reporting summary, the peer-review file and the OSF data and scripts (https://osf.io/8ahkg/) were not opened.

**Who is behind it.** All seven authors are at Google DeepMind, London; Matthew Botvinick is also at the Gatsby Computational Neuroscience Unit, UCL. They work in multi-agent reinforcement learning and cooperative AI. "The authors received no specific funding for this work." "The authors declare no competing interests." Google DeepMind's own Human Behavioural Research Ethics Committee reviewed the protocol (#19/004). A lab is showing a beneficial use of its own methods, which is institutionally convenient. The evaluation used real-stakes human groups rather than only simulation. Talal Rahwan was a named peer reviewer.

## Facts

- Setup: a graph-neural-network "social planner", trained by reinforcement learning (advantage actor–critic) in simulation, recommends which links between players to create or break. "Players decide whether to accept or reject the recommendations" (Main). Players in groups of 16 chose each round to cooperate (cost 0.05 per neighbour, benefit 0.1 to each neighbour) or defect, over 15 rounds for real money, recruited on Prolific (Main; Methods). Original study. ^f1
- Main evaluation: "Across the GraphNet planner condition and all baseline conditions, we recruit" 768 participants in 48 groups of 16 (Main). The arms were GraphNet planner (208 in 13 groups), static network (176 in 11), random recommendations (208 in 13) and rule-based cooperative clustering after Shirado and Christakis (176 in 11) (Main). ^f2
- Outcomes: groups started at 69.5% cooperation on average. Static networks ended at 42.8%, random recommendations at 57.0% and cooperative clustering at 61.2%. Under the GraphNet planner, "Groups conclude the game in round 15 with a cooperation rate of 77.7%" (Results). GraphNet beat cooperative clustering (z = 5.4, P < 0.001, adjusted) (Results). ^f3
- Learned strategy: the planner links cooperators, cuts defector–defector links, and mixes adding and cutting cooperator–defector links. It is conciliatory early and more protective of cooperators later. The result is a core–periphery network. "Rather than punish defectors with exclusion, the planner recommends they move into small, highly cooperative neighbourhoods" (Results). Under it, the average defector's payoff never fell below the average cooperator's (Results, citing Supplementary Fig. 9). ^f4
- Follow-ups: a hand-built "encouragement" planner that mimics the learned pattern (224 participants in 14 groups) matched GraphNet (z = −0.3, P = 1.000). A density-matching "neutral" planner (192 in 12) and a maximum-connectivity planner (208 in 13), 400 participants in all, saw cooperation decline. The authors conclude "On its own, network density does not offer a compelling explanation" (Results). ^f5
- Training: simulated players were fitted "to behavioural data collected in the baseline conditions of the group experiments". "We trained 30 replicates of the agent" and selected one high-performing policy for human testing (Methods). ^f6
- Sample handling: "The majority (74.2%) passed" a three-question comprehension test, and only they were grouped. Groups ended "with a mean of 14.6 participants (median 15)" because non-responders were removed. The total sample was 1,392: 560 baseline, 208 evaluation and 624 validation (Methods). ^f7

## Views

- **McKee et al.: deep RL found a better, conciliatory approach.** Prior designs separate defectors from cooperators ("decentralized ostracism"). The learned planner instead keeps defectors connected to cooperators, and "a critical mass of cooperative individuals can draw cynical outsiders into the fold" (Discussion). They conclude "AI can prove a positive, beneficial force to support human communities" (Discussion). ^v1
- **The authors: utility alone does not explain the result.** The networks "consistently reward defectors more than cooperators", yet cooperation rose. They suggest fairness preferences and conformity as likely contributors, to be tested (Discussion). ^v2
- **The authors on autonomy and governance.** The agent only made recommendations people could refuse. They propose an "exit option" and ask "Which stakeholders should direct, steer and fund AI systems in this domain?", calling participatory and democratic methods "particularly important" (Discussion). They speculate that graph networks could scale to web-scale social graphs and that language models could explain the planner's policy (Discussion). ^v3

## Summary

The paper trains an AI "social planner" to recommend new or broken connections in a networked cooperation game, then tests it on real people playing for money. The planner is a graph neural network trained by reinforcement learning against simulated players fitted to human data. Players are free to reject its suggestions.

In 16-person groups over 15 rounds, cooperation decayed on static networks (to 42.8%) and partly held up under random or rule-based clustering recommendations (57.0% and 61.2%). Under the learned planner it rose to 77.7%. Analysis of its recommendations showed a conciliatory strategy. It keeps cooperators densely linked, isolates defectors from each other, and places defectors in small neighbourhoods made almost entirely of cooperators, producing a core–periphery structure rather than segregation.

A simple rule-based imitation of this strategy matched the learned planner in a new sample. Two planners that reproduced or exceeded its network density without the conciliatory pattern let cooperation collapse. So the gain comes from whom the planner connects, not just how many links there are.

The authors present this as AI discovering a better social intervention than prior human-designed ones, notably [[Network Engineering Using Autonomous Agents Increases Cooperation in Human Groups]]. They flag consent, autonomy and governance questions for real deployment. The evidence is a single stylised game, with no measure of persistence once recommendations stop.

## Key numbers

- 768 participants in 48 groups in the main comparison; 1,392 in total across all studies (Main; Methods).
- Final-round cooperation: GraphNet 77.7%; cooperative clustering 61.2%; random 57.0%; static 42.8%; starting average 69.5% (Results).
- Encouragement planner: 224 participants, 14 groups; difference from GraphNet z = −0.3 (Results).
- Density controls: 400 participants in 25 groups (Results).
- 30 trained replicates, one selected (Methods).
- 74.2% passed comprehension; mean group size at the end 14.6 (Methods).
- Cooperators made up 96.7% of the network core and defectors 61.2% of the periphery under GraphNet (Results).

## Methods and limits

- The simulator was fitted to the baseline conditions' data, so those groups were run before the GraphNet evaluation, and the validation planners came later still. The paper describes a between-participants design but does not say the conditions were randomised at the same time. Cross-condition comparisons may include time or cohort differences.
- "Similar to GraphNet" for the encouragement planner rests on a nonsignificant test (z = −0.3), not a formal equivalence test.
- One policy was selected from 30 replicates for human testing.
- The game is stylised: one cooperate/defect choice for all neighbours, 15 rounds, Prolific participants, about 26.5 minutes. Non-responders were dropped. There is no follow-up after recommendations end and no test on a real platform.
- A Google DeepMind team evaluated its own system under its own ethics review. The human data and scripts are public (OSF) but were not checked here.
