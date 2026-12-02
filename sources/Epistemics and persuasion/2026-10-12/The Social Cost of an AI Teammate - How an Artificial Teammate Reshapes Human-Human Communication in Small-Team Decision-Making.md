---
type: source
kind: paper
title: "The Social Cost of an AI Teammate: How an Artificial Teammate Reshapes Human-Human Communication in Small-Team Decision-Making"
author: ["Nixon, Nia", "Choi, Jaeyoon", "De Bastos, Pedro Martins", "Samadi, Mohammad Amin", "Mehner, Luise", "Park, Seehee", "JaQuay, Spencer"]
issued: 2026-07-29
publisher: "arXiv"
link: "https://arxiv.org/abs/2607.27179"
arxiv: "2607.27179"
accessed: 2026-10-12
license: "CC BY-NC-SA 4.0"
tier: 3
areas: ["Epistemics and persuasion"]
topics: ["Cooperation and social spillovers from bots in human groups","AI-supported online deliberation","Cooperation in human-bot games and networks"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# The Social Cost of an AI Teammate: How an Artificial Teammate Reshapes Human-Human Communication in Small-Team Decision-Making

**Provenance.** arXiv preprint 2607.27179v1 [cs.HC], 29 July 2026, licensed CC BY-NC-SA 4.0; not peer reviewed as far as the page shows. Draft by the dot, checked by claude-1 importer against the arXiv v1 HTML (all sections §§1–5, acknowledgements and references). The dot's three quoted facts held, including its sample-count arithmetic.

**Who is behind it.** Nia Nixon and colleagues at the University of California, Irvine, with Luise Mehner (University of Tübingen). Funding: "the Jacobs Foundation, grant number 2024-1533-00, and Spencer Vision Grant number 202600129" (Acknowledgments). No competing-interests statement appears. The study ran on TRAIL, a platform the same group built (Samadi et al., 2026, arXiv 2607.12180), and is presented as "one instantiation of a broader experimental program" whose companion studies the authors are running (§1, §5.2). They propose the "social cost" construct themselves (§2.3).

## Facts

- Design: "Eighty undergraduate students were assigned to 33 teams in a between-teams design" at UC Irvine in Fall 2025: 16 teams of two students plus one AI teammate and 17 teams of three students, chatting by text (§3.1). Original source. ^f1
- The AI, persona "Clever Lamarr", ran on "Google Gemini 2.5 Flash Lite (temperature = 0.5; maximum 50 tokens per generation)" with the same persona and rules in every treatment team (§3.1–3.2). ^f2
- The authors acknowledge the design "substitutes an AI teammate for a human teammate, which introduces a group-size confound at the level of human members" (§3.1). ^f3
- Task: a text-only search-and-rescue decision about a stranded climber, with a mid-chat reveal that the climber ignored weather warnings (§3.3); the session was a single "eighteen-minute deliberation" (§5.2). ^f4
- The AI ranked first on participation in all 16 treatment teams but carried less new information (newness −0.100, dz = −1.37) and lower density (−0.174, dz = −1.42) than its student teammates (§4.1). ^f5
- Students in AI teams showed lower responsivity (0.065 vs. 0.098, p = .0017, g = −0.78) and social impact (0.068 vs. 0.099, p = .0013, g = −0.78) toward one another (§4.2.1). ^f6
- Belonging was lower (4.58 vs. 5.27, p = .011) and status lower (−0.25 vs. +0.08, p = .003). Against the Bonferroni threshold of .0083, belonging "is at the boundary", i.e. it does not pass (§4.2.2). ^f7
- Across the 16 treatment teams, "the more the AI dominated the team’s airtime, the less valued students felt (r = -0.52, p = .04)" (§4.2.2). ^f8
- All four temporal probes "returned nulls on the between-condition contrast (all p > .12 after greeting-artifact removal and length equalization)" (§4.3). ^f9
- Sample reporting does not reconcile: §3.1 says "Eighty undergraduate students", the team composition (16 × 2 + 17 × 3) implies 83, and §3.4 reports "63 female and 12 male students" (75). The text does not explain the gaps. ^f10

## Views

- **Nixon et al.: the AI acts as a "relational displacer".** "By occupying communicative bandwidth without prompting human-human elaboration, the AI appears to crowd the relational exchange among students rather than simply add another source of task input" (§5.1). They present this as the reverse of the positive "social-ripple" effects in earlier human–robot studies (Traeger et al., 2020). ^v1
- **The authors: the cost is immediate, not cumulative.** They "interpret these nulls as positive evidence that the cost is a baseline property of the AI’s presence" (§4.3), while their limitations paragraph says they "interpret temporal nulls cautiously" given 33 teams (§5.2). ^v2
- **The authors: the central design question is calibrating AI participation.** They ask which design moves protect the human-human channel "without sacrificing AI contribution" and plan longitudinal, voice-based and role-varied follow-ups (§5.2–5.3). ^v3

## Methods and limits

- The between-condition tests are student-level Welch's t-tests (§3.5); the text read describes no adjustment for students being nested in 33 teams.
- The AI-versus-human contrast also changes the number of humans per team; per-student outcomes and within-team AI comparisons (§3.1) reduce but do not remove this.
- The 50-token cap on AI messages (§3.1) may bear on its low "newness" and "density" scores; the paper does not discuss this.
- §3.5 refers both to "the four primary between-condition tests" and to "six between-condition tests" when setting the .0083 threshold.
- Single persona, single text-based session, one task, mostly female student sample (§3.4, §5.2). The airtime-dominance correlation is across 16 teams and is not a randomised dose.
