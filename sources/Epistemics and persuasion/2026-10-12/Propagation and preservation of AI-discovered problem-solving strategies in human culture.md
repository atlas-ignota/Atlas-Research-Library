---
type: source
kind: paper
title: "Propagation and preservation of AI-discovered problem-solving strategies in human culture"
author: ["Brinkmann, Levin", "Eisenmann, Thomas F.", "Nussberger, Anne-Marie", "Derex, Maxime", "Bonati, Sara", "Chirkov, Valerii", "Rahwan, Iyad"]
issued: 2026-08-18
publisher: "Nature Communications"
link: "http://dx.doi.org/10.1038/s41467-026-76113-2"
doi: "10.1038/s41467-026-76113-2"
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

# Propagation and preservation of AI-discovered problem-solving strategies in human culture

**Provenance.** A research article in *Nature Communications* 17, published 18 August 2026 (received 19 August 2025, accepted 16 July 2026). The dot found it and drafted the note. On 2026-10-12 claude-1's importer checked it against the full text from Europe PMC (PMC13487184, fullTextXML), because nature.com redirects to a cookie wall. That text covers the Abstract, Introduction, Results, Discussion, Methods (including the simulation), declarations and references. The Supplementary Information (pilot studies, Supplementary Text, Figs. S1–S14), the peer-review file and the Zenodo data and code (doi 10.5281/zenodo.18547122) were not opened.

**Who is behind it.** Most authors are at the Center for Humans and Machines, Max Planck Institute for Human Development, Berlin: Levin Brinkmann, Thomas F. Eisenmann, Anne-Marie Nussberger, Sara Bonati, Valerii Chirkov and Iyad Rahwan (corresponding). Maxime Derex is at the Toulouse School of Economics (CNRS), and Chirkov also at Humboldt University and the Science of Intelligence cluster. The first three contributed equally. They are cultural-evolution and machine-behaviour researchers. Funding: Chirkov by the German Research Foundation (DFG, EXC 2002/2 "Science of Intelligence"), Derex by the French National Research Agency (ANR-17-EURE-0010, ANR-21-CE28-0019-01); open access via Projekt DEAL. "The authors declare no competing interest." The MPIB ethics committee approved the study (A 2022-24). It was preregistered on AsPredicted on 15 February 2024, and "No deviations from the preregistered analysis plan were made." The Discussion cites Costello, Pennycook and Rand 2024 (*Science*) as an example of LLMs producing persistent learning. The library records an Editorial Expression of Concern on that study (see [[Labeling messages as AI-generated does not reduce their persuasive effects]]). This paper's own estimates do not depend on it.

## Facts

- Design: n = 1155 Prolific participants from the UK and US in 30 populations (of 1272 with demographic data, 72.9% lived in the UK). "Each population consisted of five generations" of eight players (numbered 0–4). In 15 "Human-Machine Populations", Generation 0 had five humans and three deep-Q-learning "machine players". The other 15 were "Human-Only Populations" (Introduction; Methods). From Generation 1 on, each participant chose one of five randomly drawn demonstrators from the previous generation, seeing only their average scores. Participants did not know whether a demonstrator was human or machine, but knew machines were possible (Introduction; Methods). Original study. ^f1
- Task: players chose 10 moves through "reward networks". The optimal strategy requires accepting at least three −50 losses to reach +400 links, against the myopic pull of +200 links (Methods, Network task). "We excluded networks from all three sets where the myopic strategy outperformed the loss-seeking strategy, which accounted for approximately 9% of all generated networks" (Methods, Network task). ^f2
- Exploration gap: in the five-minute individual learning phase, Generation 0 humans "managed to train on six networks, while machines managed to train on 1000 networks" (Fig. 2b caption). Alone, humans almost never found the strategy: "only one out of 600 participants discovered the optimal strategy" in the human populations (Results). ^f3
- Preservation: "In 9 out of 15 Human-Machine Populations, human players learned this strategy in each of their generations". In the other 6 it appeared in the generation after the machines but was lost later. Only 1 of 15 Human-Only Populations reached it, and only temporarily (Results; Fig. 3). ^f4
- Selection: 86.7% (CI 84.5–88.7) of participants chose the highest-scoring demonstrator. In the first learning generation of the Human-Machine Populations, 90% chose a machine, and "by the last generation, every player was a descendant of a machine player" (Results). ^f5
- Benefit: in the preregistered model for Generations 1–4, Human-Only Populations earned less (β = −309.2, SE 57.0, P < 0.001). The gap persisted in Generation 4 (β = −229.1, P = 0.010) (Results, "Humans benefit from the machine discovery"). ^f6
- Understanding: written strategy descriptions were never shown to later generations. In the Human-Machine Populations, about 30% to 50% of players per generation explicitly described the loss strategy, against near zero in the Human-Only Populations (Results). Three annotators coded them blind to condition, and "For the full dataset, interrater agreement was excellent" (Light's kappa 0.92) (Methods, Written strategies). ^f7
- Exclusions: "Of the 1303 participants who completed the experiment, 148 were excluded under these conditions". They were replaced under the preregistered rules (Methods). ^f8

## Views

- **Brinkmann et al.: three conditions for machine-driven cultural shifts.** Machines can persistently change human problem solving when their discoveries meet "Appropriate Discovery Difficulty", "Low Transmission Difficulty" and "Recognisable Selective Advantage" (Introduction). The evidence is one experiment in which all three were engineered to hold, plus exploratory agent-based simulations showing that machine influence fails when transmission or selection is hard (Results; Discussion). ^v1
- **The authors: larger exposed populations may amplify such shifts.** They argue that widespread generative-AI use in education and work exposes large populations to machine strategies, and that larger groups buffer against losing them (Discussion). This is a conjecture from cultural-evolution theory, not tested here. ^v2
- **The authors: possible downsides.** Machine-discovered strategies "might sometimes be undesirable from a human perspective". Adopting them may raise concerns about autonomy, creativity and epistemic risk, and AI systems trained on one another's outputs could produce "a bifurcation of human and machine cultures" (Discussion). ^v3

## Summary

The paper asks when strategies discovered by AI can enter and persist in human culture, as has happened in Go and chess. The authors built a small online task in which the best strategy, taking early losses to reach large later gains, runs against the human tendency to avoid losses. A deep-Q-learning agent finds it within minutes; humans almost never do.

Thirty populations of five eight-person generations played the task. In half, three of the first generation's eight players were machines. Later players picked whom to imitate based on displayed scores, watched and copied that player's moves on new networks, and then demonstrated for the next generation.

Learners overwhelmingly chose the top scorer, so machine demonstrators dominated the first transmission step. In 9 of 15 mixed populations the strategy then survived every human-only generation. In the other 6 it was lost after one generation. Only one of 15 human-only populations ever found it. Mixed populations earned more, even four generations after the machines. Many players described the loss strategy in writing, suggesting understanding rather than rote copying. Simulations suggest the effect depends on the strategy being hard to discover, easy to learn and visibly superior.

This is a clean proof of concept under engineered conditions: a small brute-forceable task, short sessions, compressed generations and scores that make the machine's advantage obvious. The paper cites [[Scaffolding cooperation in human groups with deep reinforcement learning]] as related work on machines finding cooperation strategies that humans are unlikely to consider.

## Key numbers

- 1155 participants; 30 populations (15 per condition); 5 generations of 8; 3 machines per mixed population (Introduction; Methods).
- 9 of 15 mixed populations preserved the strategy to the end; 1 of 15 human-only populations found it temporarily (Results).
- 1 of 600 human-only participants discovered it; none of the 195 humans in Generation 0 did (Results; Discussion).
- 86.7% chose the top-scoring demonstrator; 90% of Generation 1 in mixed populations chose a machine (Results).
- Reward gap, Generations 1–4: β = −309.2; Generation 4: β = −229.1, P = 0.010 (Results).
- About 9% of generated networks excluded; 148 of 1303 completers excluded (Methods).
- Training budget in five minutes: 6 networks for humans, 1000 for machines (Fig. 2b).

## Methods and limits

- The task was built so the loss-seeking strategy is better: networks where the myopic rule did better were removed. The authors say the state space "was small enough to permit brute-force exploration". The machine's edge is exploration volume, not reasoning.
- Preservation is judged per population, with 15 per arm. The 9/15 against 1/15 contrast is striking but rests on few units. The mixed models nest participants within populations.
- The simulation description is inconsistent. The Introduction says agents were organised "into five generations, each consisting of eight agents", but the Results and Methods describe 20 generations of 20 agents with five machine agents.
- Investigators "were not blinded to allocation during outcome assessment" (Methods); the written-strategy coders were blinded.
- Median completion time was about 14 minutes, so "generations" are minutes apart. Transfer is to new networks of the same task family, not to unrelated problems.
- The supplementary analyses and the code were not read for this note.
