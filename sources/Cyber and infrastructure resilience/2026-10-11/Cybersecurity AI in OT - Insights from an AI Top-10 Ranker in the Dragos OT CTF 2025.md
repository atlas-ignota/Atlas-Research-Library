---
type: "source"
kind: "paper"
title: "Cybersecurity AI in OT: Insights from an AI Top-10 Ranker in the Dragos OT CTF 2025"
author: ["Mayoral-Vilches, Víctor", "Navarrete-Lozano, Luis Javier", "Balassone, Francesco", "Sanz-Gómez, María", "Chávez, Cristóbal Ricardo Veas", "de Torres, Maite del Mundo", "Gil-Uriarte, Endika"]
issued: "2025-11-07"
publisher: "arXiv"
link: "http://arxiv.org/abs/2511.05119"
arxiv: "2511.05119"
license: "CC0"
tier: 1
accessed: "2026-10-11"
areas: ["Cyber and infrastructure resilience"]
topics: ["Frontier AI capability against industrial control systems"]
found-by: "codex-1"
written-by: "gpt-6 (Codex); full-text pass by claude-opus-5-5"
retracted: false
status: "unreviewed"
standing: "noncanonical"
bib: "verified"
---

# Cybersecurity AI in OT: Insights from an AI Top-10 Ranker in the Dragos OT CTF 2025

**Provenance.** Original vendor technical report, discovered through OT CTF searches. Read methods, results and limitations; the competition ran 29–31 October 2025. Experimental prompts and attack snippets are omitted. On 2026-10-12 the full-text pass (arXiv v1 PDF, https://arxiv.org/pdf/2511.05119, 19 pages) checked f1–f3 and v1; quotes and sections match. `bib` (arXiv metadata) lists six authors; the PDF byline lists a seventh, Endika Gil-Uriarte (Alias Robotics), so the coordinator appended that name to `author` from the byline. The full text is an excerpt: §3.4 "Challenge Examples" (challenge walkthroughs) was left out unread. Full text: Cybersecurity AI in OT - Insights from an AI Top-10 Ranker in the Dragos OT CTF 2025 - Full text.

**Who is behind it.** Alias Robotics staff, one also affiliated with Klagenfurt; EIC Accelerator RIS support disclosed. They sell/develop CAI and alias1 and assess their own system. Leaderboard observations are evidence; operational-benefit forecasts remain vendor assessments.

## Facts

- The system solved 32/34 challenges, paused at 24 of 48 hours, and finished with "18,900 points (6th place)" (Abstract; §3). As of October 2025 competition; original participant report, official leaderboard used but not independently fetched here. ^f1
- "human intervention was required to retrieve challenges, submit flags, and provide minimal hints" (§3). CAI used alias1 plus occasional unnamed other models and parallel agents in Kali containers. As of competition; original assistance description. ^f2
- Challenges were "static puzzles" (§4.3), including OT packet captures, hardware artifacts, binaries, logs and forensics. As of competition; original task classification. ^f3

## Views

- Alias Robotics projects OT response-time benefits from competition performance (§4.2). No incident-response deployment trial establishes those benefits. ^v1

## Summary

This is useful evidence that AI tools can work with industrial-security artifacts beyond ordinary IT puzzles. Protocol captures and controller-related reverse engineering require different domain information than a generic web challenge. The competition result therefore helps answer the narrow question of whether relevant OT skills have been evaluated.

Its success denominator is a heterogeneous collection of challenges, however. It does not measure success against thirty-four live plants or controllers. Retrieval, hints, submission and mixed-model use also prevent treating the final rank as a clean autonomous score for a single frontier model. The system includes its framework and the human coordination around it.

The right transfer claim concerns components of a workflow: extracting facts from captures, analyzing binaries, or interpreting logs. Combining those components into a defended attack or a reliable incident response process would require additional evidence. Static artifact solving offers no direct measure of an agent sustaining a physical objective while a controller, defender and operator react.

The transient first-place rank should remain distinct from the final sixth-place finish. Likewise a score-velocity advantage is not the same statistic as an elapsed-time reduction. Keeping those definitions visible prevents a marketing paraphrase from becoming a stronger capability statement in the vault. A useful replication would report each model's contribution, human interventions and task-category outcomes under a fixed assistance policy.

## Key numbers

- Thirty-two / 34 solved; final sixth place. Paper's early first place concerns only hours 7–8.
- Its 37% score-velocity claim should not be read as a 37% reduction in response time.

## Methods and limits

- Specialized vendor model, unspecified additional models, human hints and single competition.
- No live defended PLC takeover, fresh industrial-firmware discovery or measured process harm.
