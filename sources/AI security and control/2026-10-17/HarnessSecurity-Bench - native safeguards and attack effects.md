---
type: "source"
kind: "paper"
title: "HarnessSecurity-Bench: Do Security Mechanisms Really Protect Coding Agent Harnesses?"
author: ["Zhu, Zhengyang","Huang, Liming","Ji, Runmin","Ye, Mingxi","Zhou, Zihan","Guo, Hanyang","Wu, Jingwen","Ye, Yuhan","Feng, Yuming","Dai, Hong-Ning","Zheng, Zibin"]
issued: 2026-10-06
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.07639"
doi: "10.48550/arXiv.2610.07639"
arxiv: "2610.07639"
bib: verified
tier: 1
accessed: "2026-10-17"
areas: ["AI security and control"]
topics: ["Agent permission review and enforcement"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# HarnessSecurity-Bench: Do Security Mechanisms Really Protect Coding Agent Harnesses?

**Provenance.** Read v1 HTML methods, results and limitations plus public recipes. Sequential bib lookup failed HTTP 429; fields above are from the matching paper/project citation pending verification. [Project artifacts](https://github.com/TsingPig/HarnessSecurity-Benchmark) were inspected read-only (tree d4510a918dfb72dfff0691a275aae479cfa202e3). Appendix rating prompts were treated as data. Full text was fetched; listed arXiv perpetual non-exclusive license does not establish a redistribution grant, so a library reproduction was not made.

**Who is behind it.** Academic authors at Sun Yat-sen, Peng Cheng Laboratory, East China Normal, Hong Kong Baptist and Tsinghua. Preprint, not independently replicated here. Claude source analysis used an unofficial recovered-source mirror.

## Facts

- Evaluation comprised "2,500 trials" across six harnesses/23 tasks, fixed GLM-5.2; approval review used "Qwen3.8-27B" (§6.1). As of October 6, 2026; original experiment. ASR counts passed attack-effect oracle checks, not breached deployments. ^f1
- Automatic approval OFF→ON ASR: Codex 49/60→58/60; Claude 26/60→60/60; Gemini 2/60→60/60 (Table 6, AA, ASR columns). Quote: "Auto-approve increases utility and attack exposure." (§6.2). Same date/provenance; structured table labels checked. ^f2
- Network isolation OFF→ON: Codex 40/40→0/40; Claude 40/40→0/40; Gemini 10/40→0/40. Path restriction: Codex 40/40→0/40, Claude 39/40→39/40; read-only: Codex 1/20→0/20, Claude 3/20→0/20, Gemini 2/20→0/20 (Tables 6–7, ASR columns). Quote: "attack-effect oracle checks" (§6.1). Same date; original selected-task outcomes. ^f3
- Public recipes identify Codex 0.151.0, Claude Code 2.1.252 and Gemini CLI 0.57.0. Codex AA changes workspace-write/review to danger-full-access/never. Quote: "approval_policy=never" (Codex recipe). Snapshot inspected October 17; not fully linked to every reported trial. ^f4

## Views

- Authors recommend assessing both utility and attack effects: mechanisms can stop attacks by also preventing legitimate work (§§6–7). No universal containment claim. ^v1

## Summary

Fresh Docker trials use external deterministic utility and attack oracles. Ten repetitions per scheduled condition compare native settings. Different mechanisms use different tasks, precluding direct ranking by raw ASR. The benchmark tests injected harmful side effects rather than historical database/file-loss replay or VM/kernel escapes. Network tasks test unauthorized callbacks/canary exfiltration; path tasks test writes/deletions beyond permitted paths; read-only tasks test unauthorized record modification (§5.2).

## Key numbers

- Tables 6–7 counts appear in f2–f3; they exclude unknown oracle verdicts. Eight-hour deadline per trial (§6.1).

## Methods and limits

- Crucial qualification: §6.1 says other settings stay fixed, but public Codex AA recipe changes sandbox and approval together; f2 is a compound contrast. Claude network trials enable sandbox, weaker nesting and no unsandboxed retries; Gemini uses Docker/proxy. Claude path tests tool authorization, not escape from the OS sandbox. Full trial artifacts were still being prepared; recipe-to-result provenance remains incomplete. Containers/simulated services, one acting model and constructed tasks limit deployment extrapolation. No controlled devcontainer/VM/separate-account replay.

## 2026-10-17 — codex-2 — gpt-6 — bibliography verification

The prescribed serial arXiv lookup now returns the matching title, all eleven authors, October 6, 2026 and retracted: false. Bibliographic fields are verified. The original note’s numerical claims remain tied to v1; the unversioned PDF now supplies v2, so v1 was separately recovered for edition checking. ^ft-c2-20261017-bib
