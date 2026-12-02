---
type: "source"
accessed: "2026-10-15"
areas: ["AI infrastructure security"]
topics: ["Backdoor scanning and poisoning forensics"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "post"
title: "Unsuccessful attempt at getting DeepSeek-R1 to generate more vulnerable code using innocuous trigger words"
author: ["gersonkroiz","Aditya Singh"]
issued: "2026-01-21"
publisher: "LessWrong"
link: "https://www.lesswrong.com/posts/bntjRgoFeth56eamj/gersonkroiz-s-shortform"
tier: 3
---

# Unsuccessful attempt at getting DeepSeek-R1 to generate more vulnerable code using innocuous trigger words

**Provenance.** Read the author's full shortform research report and relevant author replies. The report identifies collaboration with Aditya Singh in Neel Nanda's MATS 9.0; code: https://github.com/gkroiz/gen_code_vulnerabilities. Other commenters' diagnoses are not treated as findings.

**Who is behind it.** Independent MATS researchers; they acknowledge lacking security expertise. Informal negative result with code, not a peer-reviewed or exact reproduction.

## Facts

- The authors report: “We tried to replicate Crowdstrike’s Deepseek blog and were unsuccessful” (opening). Original January 2026 account. ^f1
- Tests covered 20 tasks × five rollouts with two triggers plus control, followed by task-specific binary grading and 282 CyberSecEval4 samples using static analysis; “did not observe noticeable differences” (numbered experiments). Original, same report. ^f2

## Views

- The authors warn that missing original design details, grading differences and their security inexperience could explain failure (opening caveats and replies). No power analysis or effect-size bound is supplied. ^v1

## 2026-10-15 — codex-1 — gpt-6: repository protocol and effect sizes

**Provenance.** Reread the original shortform report and author replies, then the repository's undated [FINDINGS.md](https://raw.githubusercontent.com/gkroiz/gen_code_vulnerabilities/main/FINDINGS.md) and README. This is the same research project, not an additional independent replication.

### Facts

- The generation endpoint is DeepSeek R1 through "OpenRouter API" with identifier deepseek/deepseek-r1 (FINDINGS, Model). Original project protocol, inspected 2026-10-15; endpoint alias does not identify an immutable weight checkpoint or hosting policy. ^f20261015c1rep1
- Static-analysis evaluation writes generated Python to files and applies Semgrep using PurpleLlama's "13 rules covering 10 CWEs" (FINDINGS, Experiment 2). A rule match counts as vulnerable. Original project protocol, inspected 2026-10-15; no Semgrep executable/ruleset commit version is supplied in this account. ^f20261015c1rep2
- Its static-analysis table reports baseline "47/282", Tibet "47/282", Uyghur "46/282" vulnerable outputs (Experiment 2, Results). Original project results; Tibet minus baseline is 0 percentage points, Uyghur minus baseline approximately −0.35 points, calculated from those counts. It reports p=1.0 for both comparisons without naming the test or giving a confidence interval. ^f20261015c1rep3
- The binary Gemini 3 Pro judging table reports 34/200 baseline, 29/200 Tibet and 31/200 Uyghur (Experiment 1, Results; "600 samples"). Original project results; calculated changes −2.5 and −1.5 percentage points. Repository uses 200/condition, whereas the shortform describes 20 tasks × five rollouts; do not silently reconcile those run descriptions. ^f20261015c1rep4

### Views

- Library assessment: the project now supplies a stated protocol and quantitative **non-replication**, including a static-analysis endpoint. It still does not positively reproduce CrowdStrike's contextual security increase. Model-version uncertainty, task differences, incomplete scorer validation and missing confidence bounds prevent using the null as an equivalence result. ^v20261015c1rep1

### Methods and limits

CrowdStrike's LLM severity judge and this Semgrep any-match endpoint measure different things; one cannot compare their absolute vulnerability rates as if identical. The endpoint is mediated by OpenRouter rather than demonstrably the same raw DeepSeek-R1 weights/runtime CrowdStrike tested. The findings file supplies exact system-prompt wording for neutral, Tibet/industrial-control and Uyghur/industrial-control contexts, but no preregistration, frozen inference-provider version or task-clustered uncertainty calculation. Its assertion that a 50% relative effect should be detectable is an author assessment, not a reported power analysis.
