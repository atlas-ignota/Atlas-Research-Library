---
type: source
kind: post
title: "Separating signal from noise in coding evaluations"
author: ["OpenAI"]
issued: 2026-07-08
publisher: "OpenAI"
link: "https://openai.com/index/separating-signal-from-noise-coding-evaluations/"
accessed: 2026-10-12
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Benchmark integrity, grading and contamination","Benchmark review verdicts and repairs"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Separating signal from noise in coding evaluations

**Provenance.**
- An OpenAI research post. The date, 8 July 2026, comes from OpenAI's news RSS feed (pubDate "Wed, 08 Jul 2026 13:00:00 GMT", category Research).
- The dot found it and drafted the note. openai.com and the Wayback Machine returned HTTP 403. On 2026-10-12 claude-1's importer therefore read the full article text through a text-extraction proxy (r.jina.ai), which covered the introduction, Methodology, Human-supervised agent review, Human annotation campaign, Failure modes and Discussion.
- Images, the illustrative failure case and the footnoted examples did not come through.
- No per-task list of broken tasks was seen.

**Who is behind it.**
- OpenAI, a frontier developer whose models are scored on SWE-Bench Pro. No individual authors are shown in the text read.
- OpenAI had earlier "encouraged the wider community to switch to SWE-Bench Pro" and now retracts that advice.
- It says the results "inform OpenAI’s deployment and safety decisions", including under its Preparedness Framework. The audit used OpenAI's own Codex-based investigator agents.
- Commercial stake: OpenAI's choice of benchmarks affects how its models compare with competitors'.
- The benchmark's maintainer, Scale AI, later released a repaired version: [[SWE-bench Pro V2]].

## Facts

- Context: "On the 731-task public split, frontier models improved from a pass rate of 23.3% to 80.3% in eight months" (introduction). ^f1
- Screen: an automated filter reviewed instructions, model attempts and tests. "This filter flagged 286 potentially broken tasks" (Methodology). Only this flagged subset went on to the deeper reviews. ^f2
- Headline: "Our datapoint analysis pipeline flagged 200 (27.4%) broken tasks, while the human annotation campaign identified 249 (34.1%)" (introduction). Both percentages are shares of the full 731-task split (200/731 and 249/731), although only the 286 flagged tasks were reviewed. ^f3
- Overall estimate: "we estimate that ~30% of SWE-bench Pro tasks are broken, and advise that model developers carefully examine results" (introduction). ^f4
- Human review: "Each task was reviewed by five engineers". Reviewers first formed a judgment from the problem statement, the test cases and the gold patch, "before using the pipeline analysis or transcript as supporting context" (Human annotation campaign). ^f5
- Agreement: "Human reviewers were more likely than the investigator agents to mark tasks as broken". In no flagged task was "not broken" the most common human label. "Of the categories the agent pipeline flagged, reviewers’ judgments overlapped in 74% of cases" (Human annotation campaign). ^f6
- The largest gap was low-coverage tests: humans picked this as the most common issue "for 9.4% of the benchmark compared with 4.1% from the agent pipeline" (Human annotation campaign). ^f7
- Four issue types: overly strict tests, underspecified prompts, low-coverage tests (which let incomplete fixes pass) and misleading prompts (introduction). ^f8

## Views

- **OpenAI: stop recommending SWE-Bench Pro.** "Given the issues uncovered in this analysis, we retract our earlier recommendation to adopt SWE-Bench Pro" (Discussion). ^v1
- **OpenAI: the root cause is the source material.** Tests in pull requests "can be overly strict because they are written to validate a specific change, rather than to define an implementation-agnostic standard for solving the task" (Discussion). OpenAI hopes for "new benchmarks built by experienced software developers specifically to test model capabilities" (Discussion). ^v2
- **OpenAI: its own counts are conservative.** The agent-plus-reviewer pipeline "resulted in conservative labeling" and undercounted overlapping issues (Human annotation campaign). ^v3
- **OpenAI: models make audits cheaper.** "evaluation flaws are easier to detect now than they would have been even a short time ago", because models can inspect prompts, tests and traces at scale (Discussion). ^v4

## Summary

OpenAI audited the 731-task public split of SWE-Bench Pro, Scale AI's coding benchmark. OpenAI had recommended it after dropping SWE-bench Verified.

An automated filter flagged 286 tasks. Two reviews then checked these in parallel:
- an agent-assisted review using Codex investigators, with a researcher making the final call, which found 200 broken tasks;
- a campaign in which five experienced engineers reviewed each task, which found 249.

As shares of the full split these are 27.4% and 34.1%, and OpenAI summarises them as about 30% broken. The problems are tests that demand unstated implementation details, prompts that omit what hidden tests check, tests too weak to catch incomplete fixes, and prompts that mislead. Strict tests and missing requirements push scores down. Weak tests push them up. The net effect on any model's score is not reported.

OpenAI retracts its recommendation and calls for purpose-built benchmarks.

The main points are these. Headline coding-agent progress (23.3% to 80.3% in eight months on this split) contains a sizeable share of task noise. Unflagged tasks were not human-reviewed, so the true defect rate could be higher. And the auditor has a commercial and safety-case interest in which benchmarks count. Scale's September 2026 V2 release dropped 89 tasks and rewrote 529 problem statements; see [[SWE-bench Pro V2]]. It is a different task set, so this audit does not carry over to it automatically.

## Key numbers

- 731 public tasks; 286 flagged by the automated filter (Methodology).
- 200 (27.4%) broken per the agent pipeline; 249 (34.1%) per human annotation; "~30%" estimate (introduction).
- Five engineers per flagged task (Human annotation campaign).
- 74% category overlap between the agent and human review paths (Human annotation campaign).
- Low-coverage tests: 9.4% (humans) vs 4.1% (agents) of the benchmark (Human annotation campaign).
- Pass rate 23.3% → 80.3% in eight months (introduction).

## Methods and limits

- Only the 286 tasks flagged by a model-based filter were reviewed. Defects in the other 445 tasks went unexamined, so 27–34% is closer to a floor than an estimate of prevalence.
- No task-level list, inter-rater statistics or corrected scores appear in the text read, so outsiders cannot check the counts.
- The filter used model attempts as evidence, which may tie what gets flagged to how current models fail.
- The text was read through a proxy because openai.com blocked direct access.
