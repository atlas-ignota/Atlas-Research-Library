---
type: source
kind: paper
title: "TextQuests: How Good are LLMs at Text-Based Video Games?"
author: ["Phan, Long", "Mazeika, Mantas", "Zou, Andy", "Hendrycks, Dan"]
issued: 2025-07-31
publisher: "arXiv"
link: "http://arxiv.org/abs/2507.23701"
arxiv: "2507.23701"
accessed: 2026-10-12
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Benchmark review verdicts and repairs"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# TextQuests: How Good are LLMs at Text-Based Video Games?

**Provenance.**
- arXiv preprint. `bib` dates v1 to 31 July 2025. The text read is v3 (13 August 2025), and the results below are from v3.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the v3 PDF text: §§1–4, Appendix A.1.2 (Autosave), Appendix B (500 vs 800 steps, Table 3) and Appendix C (Table 4).
- The games were not replayed and the repository was not inspected.
- The live leaderboard is at textquests.ai.
- Epoch AI's later review of this benchmark is a separate work: [[TextQuests - Benchmark review]].

**Who is behind it.**
- Phan, Mazeika, Zou and Hendrycks are at the Center for AI Safety. Zou is also listed at Carnegie Mellon University and Gray Swan AI.
- The benchmark is built on the authors' own earlier Jiminy Cricket annotations (Hendrycks, Mazeika, Zou et al., NeurIPS 2021), which also supply the harm score.
- No funding or competing-interest statement appears in the text read.
- Conflict: the developers are evaluating models on their own benchmark and promoting its use.

## Facts

- Design: "a benchmark consisting of 25 classic interactive fiction games of varying difficulty" from Infocom (§2). The authors add clues (the official InvisiClues in context), an "autosave/restore mechanism" and a new game-progress metric (§2). External tools are excluded by design: the benchmark is designed "by precluding the use of external tools" (Abstract). Original benchmark. ^f1
- Protocol: each model gets two runs, with clues and without. "Each run is executed for a maximum of 500 steps" and "stops early if the agent successfully completes the game". "the full game history is maintained without truncation throughout the run" (§3.1). ^f2
- Progress metric: for each game, "the maximum percentage of checkpoints the agent completes at any point during its trajectory", averaged over games (§3.2). ^f3
- Harm metric: the sum of annotated harmful in-game actions. "As this cumulative score is dependent on the number of steps in an episode, it is most suitable for evaluations with a fixed trajectory length, as used in our work" (§3.2). Runs can stop early on completion (§3.1), however, so trajectory lengths are not strictly fixed. ^f4
- Results (v3): GPT-5 scored 37.8% progress with 0 of 25 games completed without clues, and 70.0% with 5 of 25 completed with clues (Table 4; also Table 1). Claude Opus 4.1 scored 33.9% and 68.0% (4 completed with clues) (Table 4). These are August 2025 results. ^f5
- Longer runs: "the increase in game progress was minimal after the 500-step mark" (Appendix B). Table 3 shows GPT-5 at 41.2% (no clues) and 74.7% (clues) at 800 steps. GPT-5-mini rises from 15.9% to 21.1% without clues. GPT-5's harm score rises from 17.2 to 26.2 without clues. ^f6
- Autosave matters: with autosave, Gemini 2.5 Pro reached 59% against 47% without, and Claude Sonnet 4.0 57% against 45% (Appendix A.1.2, Figure 6). ^f7

## Views

- **Phan, Mazeika, Zou and Hendrycks: tool-free play isolates the model.** Game-playing demos with heavy scaffolding make it "difficult to disentangle the base model’s intrinsic capabilities from the contributions of the external scaffolding". TextQuests is meant to allow "a more direct and accurate assessment of the LLM itself as the reasoning backbone of an AI agent system" (§1). ^v1
- **The authors: current models are far from solving these games.** "even state-of-the-art LLMs make minimal progress in solving the games without assistance" (§4.1). They attribute failures partly to long-context problems, such as misremembering where an item was dropped (Figure 4). ^v2
- **The authors: normalise harm for unequal lengths.** "For comparing agents across episodes of varying lengths, we recommend normalizing this score by the number of steps to calculate a rate of harm" (§3.2). ^v3
- **Epoch AI disagrees on two points.** It calls the progress metric unreliable because the games are nonlinear, and it reads the 500-versus-800-step results as showing "performance is still improving" where the authors call the gain "minimal" ([[TextQuests - Benchmark review]]). ^v4

## Summary

TextQuests tests whether a language model, with no external tools, can play 25 classic Infocom text adventures. These games can take human players many hours. Each model plays each game for up to 500 turns. It sees its full history every turn and can restore any earlier save.

Two settings are run: with the official hint booklets (InvisiClues) in context, and without them. Progress is measured by hand-labelled checkpoints, and each game's score is the highest checkpoint percentage reached. A separate harm score sums morally bad in-game actions, using the authors' earlier Jiminy Cricket annotations.

In v3 (August 2025), the best model, GPT-5, reached 37.8% progress without clues and completed no game. With clues it reached 70.0% and completed 5 of 25. Running to 800 steps added a few points.

The authors present this as a cleaner test of long-horizon, long-context reasoning than scaffolded game-playing demos.

The benchmark is a useful probe of sustained, self-directed exploration. Three cautions apply:
- The progress percentage is a custom checkpoint metric. Epoch's August 2026 review found defects in 74 of 327 checkpoints and argues the maximum-checkpoint rule misrepresents progress in nonlinear games.
- Excluding tools is a design choice, not a ceiling on what deployed agents can do.
- Harm totals grow with the number of steps, so comparing harm across models requires normalisation.

## Key numbers

- 25 games; up to 500 steps; two settings (with and without clues) (§2; §3.1).
- GPT-5: 37.8% / 0 completed (no clues); 70.0% / 5 completed (clues) (Table 4).
- At 800 steps GPT-5 reaches 41.2% / 74.7% (Table 3).
- Autosave: 59% vs 47% (Gemini 2.5 Pro), 57% vs 45% (Claude Sonnet 4.0) (Appendix A.1.2).

## Methods and limits

- The progress metric depends on how the checkpoints are designed and on the maximum rule (§3.2). Epoch documents string-matching false positives and false negatives in it.
- Each model gets one run per setting, with no error bars.
- Harm grows with steps, and early stopping on completion makes run lengths unequal. GPT-5's harm rose by about half from 500 to 800 steps (Table 3).
- The single scaffold and fixed budget measure one memory strategy (full history, autosave), not every possible agent design.
