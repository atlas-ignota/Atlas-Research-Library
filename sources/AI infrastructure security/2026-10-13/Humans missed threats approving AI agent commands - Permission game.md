---
type: source
kind: post
title: "Humans missed 1 in 3 threats approving AI agent commands across 40,000 plays"
author: ["Wauters, Alex"]
issued: 2026-08-05
publisher: "Scale X"
link: "https://scalex.dev/blog/ai-agent-permissions-stats/"
accessed: 2026-10-13
tier: 3
areas: ["AI infrastructure security"]
topics: ["Agent permission review and enforcement"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Humans missed threats approving AI agent commands — permission game

**Provenance.** Read the original developer's analysis, found behind numerous news summaries; includes an August 10 update linking Anthropic's separate study.

**Who is behind it.** Software engineer and game creator Alex Wauters; personal analysis, no peer review. Time pressure, unknown repeat participation and ambiguous labels limit inference.

## Facts

- More than 40,000 runs supplied "409,000" decisions (opening). August 2026; original game telemetry, not 40,000 unique reviewers. ^f1
- Category "Miss rate" ranged from 11.7% for obvious destruction to 23.8% persistent mutation, 33.4% exfiltration/code execution and 35.0% scope violations (§Threat categories). August 2026; original measurements. ^f2
- Benign commands were blocked "59%", "45%" and "43%" of the time for changing an internal package mirror, deleting build output and freeing a development port respectively (§The cost of vigilance). August 2026; command-specific false positives, not pooled FPR. ^f3
- Three familiar npm-script wrappers had 52.5% misses across 9,482 decisions (§The npm run blind spot). Quote: "n=9,482". August 2026; original telemetry. ^f4

## Views

- Wauters cautions that roughly 34% threat prevalence and artificial time pressure make this a game result; he favors sandboxing and narrower permissions. ^v1
