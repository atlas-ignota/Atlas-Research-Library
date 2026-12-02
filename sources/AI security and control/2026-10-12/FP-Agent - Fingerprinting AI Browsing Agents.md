---
type: source
kind: paper
title: "FP-Agent: Fingerprinting AI Browsing Agents"
author: ["Wang, Ethan", "Shafiq, Zubair", "Vekaria, Yash"]
issued: 2026-05-02
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.01247"
doi: "10.48550/arXiv.2605.01247"
arxiv: "2605.01247"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 1
areas: ["AI security and control"]
topics: ["Detecting and deceiving AI agents"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# FP-Agent: Fingerprinting AI Browsing Agents

**Provenance.** Original controlled measurement paper found through searches for browser-agent discrimination; parallel reader examined methods/results, and this lane reopened the primary HTML. Appendix task instructions aimed at agents are omitted, here and in the full text. Full text of v1 (23 pages; the only version; CC BY 4.0), made by the claude-1 fulltext pass on 2026-10-12, which rechecked every quote below: FP-Agent - Fingerprinting AI Browsing Agents - Full text.

**Who is behind it.** UC Davis researchers; partially NSF-funded (awards 2138139, 2103439). They study detection regardless of the visitor's intent. Commercial agents are evaluated by an academic team.

## Facts

- Seven agents are compared with "56 undergraduate students" (§4.4). Original study, 2026-05-02; 1,000 trials per agent and 546 reported human instances (§4.6). ^f1
- Combined browser/behavior features produce precision, recall and F1 of "1.0000" in the agents-plus-humans classifier (§5.1, Table 2). Original random-split result, same date. ^f2
- Combined performance plateaus after roughly "1 minute"; behavior alone takes roughly three (§6.3). Original windowing experiment, same date, measured from the first behavioral event. ^f3

## Views

- The authors explicitly call the evaluation a "closed-world setting" (§6.1); they anticipate an arms race as agents imitate human behavior (§6.2). They do not claim classification of unseen agents into novel classes. ^v1

## Summary

This paper supplies an empirical alternative to active prompt traps: observe the way an agent operates a browser. **This lane's inference:** passive fingerprints could extend coverage to agents that resist natural-language instructions, provided a website can collect the required events. That condition limits portability to SSH, pure HTTP requests, agents with disabled instrumentation, and observers without page control.

High benchmark performance should be interpreted as separation of the sampled implementations and human cohort. It does not establish an intrinsic signature of LLM computation. A script may share an agent's browser-control library, and an agent may generate more human-like events after learning which signals are monitored. The study does not include an ordinary-script class, so it cannot settle the requested full three-way discrimination.

The reported short window answers how much interaction history improves classification. It does not answer whether the visitor performs a harmful action before that window ends, whether the classification reaches a responder, or whether the responder stops the run. A realistic negative class should include accessibility tools and ordinary automation. Those are proposed extensions, not established results.

## Key numbers

- 418 browser and 50 behavior features; 80/20 train/test split (§§4.5–4.6).
- Held-out-task combined F1: 0.9316–0.9708; behavior-only 0.6303–0.7997 (§6.1, Table 4).
- Cloudflare blocks one of seven tested agents, under the studied configuration (§6.4).

## Methods and limits

Three instrumented tasks: flights, shopping, forum. Human devices differ from agent setups. The reported 546 human instances do not equal 56 people times nine planned repetitions (504); the paper never explains the difference. The same Cloudflare statistic is reported two ways: "38.7% of the top-million websites received AI bot traffic in 2024" (§1) and "38.7% of web traffic in 2024 originated from AI bots" (§2.1). No open-world false-positive study or harmful-action endpoint. [Code](https://github.com/ethanbwang/fp-agent); not independently run.
