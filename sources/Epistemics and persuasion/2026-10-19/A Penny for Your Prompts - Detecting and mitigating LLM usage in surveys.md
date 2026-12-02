---
type: "source"
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["Online research respondent fraud and AI contamination"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "A Penny for Your Prompts: Experiments Detecting and Mitigating LLM Usage by Survey Respondents"
author: ["Xu, Zane","Malkin, Nathan"]
issued: "2026-07-01"
publisher: "arXiv"
link: "https://arxiv.org/abs/2607.00403"
arxiv: "2607.00403"
tier: 2
---

# A Penny for Your Prompts: Experiments Detecting and Mitigating LLM Usage by Survey Respondents

## Provenance
Read arXiv v1 HTML and PDF through a delegated reader. The PDF identifies SOUPS 2026, August 23–26, Hannover; this note uses the verified arXiv bibliography. Found through searches for dated Prolific/MTurk assistance measurements. The arXiv deposit licence is nonexclusive; the PDF grants personal/classroom copying rather than a general public reuse licence, so no full-text companion was made.

## Who is behind it
Zane Xu and Nathan Malkin, New Jersey Institute of Technology. Original IRB-reviewed field experiment; no funding or conflict statement was identified in the read text. They combine interaction logs, self-report and manual heuristics, openly acknowledging missing ground truth.

## Facts
- July–August 2025 fieldwork states "Our final participant count was 250" US adults with >98% platform approval: 150 Prolific and 100 MTurk; MTurk required 100 approved HITs (§3.3). Conditions differ by platform and are not a full factorial design. Original experiment. ^f1
- Matched baseline conditions flag 8% of 50 Prolific versus 83.7% of 49 MTurk respondents (§4.3.2). These are heuristic suspected-assistance shares in one drone questionnaire. The authors state "we lacked a ground truth for determining whether any responses were truly LLM generated" (§3.6). Original 2025 field data, not representative panel prevalence. ^f2
- Heuristics include survey-text copying plus pasting ≥10 words, repeated open-answer pasting, telltale model strings or admitted use (§4.1). A tab-switch classifier has 79.9% accuracy, reported as "predicting suspected LLM responses (79.9%)", and F1 0.545 against those heuristic labels (§4.1.3), not against independently observed ChatGPT use. Original exploratory detection evaluation. ^f3
- Asking Prolific respondents to avoid AI yields 0% flags versus 8% baseline, but the adjusted comparison is not significant (§4.3.4). Disabling paste on MTurk still yields "at least 27.5% of participants may have used LLMs" under manual scrutiny, with 29.4% low-quality answers and 13.7% missing keystroke data (§4.3.3). Different scrutiny in that condition precludes treating the reduced flag count as a validated improvement. Original 2025 experimental conditions. ^f4

## Views
- Xu and Malkin favor interaction monitoring and multiple indicators; they caution that disabling paste can produce other poor answers and that manual retyping/screenshots can evade their heuristics. Their field observations concern human assistance; separate February 2026 agent tests should not be back-projected into the 2025 sample. ^v1

## Summary
The paper compares one survey's field responses across Prolific and MTurk while varying length, an anti-AI request and copy/paste controls. Its baseline groups differ sharply: 4/50 Prolific and 41/49 MTurk participants satisfy suspected-LLM heuristics. Those striking rates are sample- and method-specific. The authors explicitly lack true live-response labels; ordinary editor use can resemble AI, while retyping can escape.

The detection rules are developed by inspecting the collected behavior rather than evaluated against a separate ground-truth sample. A tab-switch classifier is therefore judged against the same kind of heuristic suspicion, not known AI use. A small student pilot with assigned LLM/no-LLM conditions did not translate cleanly to the platform behavior. Neither the 0% rate after asking Prolific participants to avoid AI nor paste-blocking establishes a reliable, general mitigation effect: comparisons are small, adjusted tests are nonsignificant, and the paste-blocked responses develop other quality problems.

Separate 2026 trials of commercial agents show that completion and self-identification depend on agent and prompting. They are laboratory capability tests rather than proof of what generated the earlier field answers. The work is useful precisely because it preserves practical measures and admits the verification gap; it supplies no published political-poll distortion.

## Key numbers
- §3.3: 250 total; baseline Prolific 50 and MTurk 49.
- §4.3.2: 8% versus 83.7% heuristic flags; §4.1.3 classifier 79.9% accuracy, F1 0.545 against heuristic labels.

## Methods and limits
One instrument, small selected US samples; heuristic labels and exploratory thresholds; no live ground truth. Randomized/modified conditions are not fully crossed across platforms. Keep possible human assistance separate from autonomous agents.
