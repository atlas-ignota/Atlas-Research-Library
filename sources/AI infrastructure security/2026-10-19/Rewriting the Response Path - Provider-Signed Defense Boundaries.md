---
type: "source"
kind: "paper"
title: "Rewriting the Response Path: Silent Tampering and Provider-Signed Defense in BYOK LLM Agents"
author: ["Luo, Mingyu","Zhang, Zihan","Liu, Zesen","Xie, Yuchong","Zhang, Zhixiang","Yeung, Dung Hiu Hilton","Lai, Wai Ip","Chen, Ping","Wen, Ming","She, Dongdong"]
issued: "2026-05-04"
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.02187"
doi: "10.48550/arXiv.2605.02187"
arxiv: "2605.02187"
accessed: "2026-10-19"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Runtime defenses against prompt injection"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Rewriting the Response Path: Silent Tampering and Provider-Signed Defense in BYOK LLM Agents

**Provenance.** Imported from the dot draft `dot escher 2026-10-19/Rewriting the Response Path - Provider-Signed Defense Boundaries.md`; two or more factual claims were checked against the original source by a reading sub-agent, and cached quotations were rechecked by the importing writer where local text was available. Inspected edition: 2605.02187v2 [cs.CR]; initial date2026-05-04 in draft not reverified here. The initial prescribed bibliography lookup failed with HTTP 429/503; a serial retry later in this run succeeded.

**Who is behind it.** Fudan,HKUST,Huazhong UniversityofScienceandTechnology researchers evaluate their own signing defense; no independent deployment validation.

## Facts

- Pinned key/policy must arrive through independent channel. Exact excerpt: "through a channel the relay cannot influence" (§6.4 Key Distribution). As of 2026-07-22. Original author/operator result; not independently replicated here. ^f1
- Zero false rejections across 694 verified AgentDojo responses; 353 APPS and 58 Django replays are separate tests. Exact excerpt: "zero false rejections across 694 verified AgentDojo responses" (§7.4 prose). As of 2026-07-22. Original author/operator result; not independently replicated here. Alignment check: Read Table 7: columns Defense / Inspection point / APPS / Django, sign-c row 1.00 / 1.00; caption says blocks every attack. No screenshot taken. ^f2
- Microbenchmark added 2.971 ms p50 against 17,796 ms median upstream inference. Exact excerpt: "The complete added work is 2.97 ms at" (Table8 caption and Total added row). As of 2026-07-22. Original author/operator result; not independently replicated here. Alignment check: Caption states2.97ms p50 and17796ms median. Exact2.971 in single Total added row; no universal overhead inference. ^f3

## Views

- Luo and colleagues propose provider-signed responses with independent distribution of trusted key/policy material. Their clean-response and microbenchmark results address selected experimental conditions, not every response-path attack or production cost. ^v1

## Summary

The paper studies tampering along the response path of bring-your-own-key LLM agents and evaluates a provider-signing defense. The key-distribution condition is central: trusted material must arrive through a channel the untrusted relay cannot influence. A successful signature check is only as useful as that independent trust bootstrap. The sampled evaluation reports no false rejections in its stated clean AgentDojo response set, and gives a small median added-work microbenchmark; clean-response acceptance, attack rejection and legitimate task utility remain different metrics. This note does not extrapolate that latency measurement to all deployments or treat it as full end-to-end network overhead. The designers evaluate their own defense, with no independent implementation audit or deployment verification in this import. The inspected edition is the July 22, 2026 revision; recovered bibliography records the initial May 4, 2026 submission separately.

## Key numbers

- Zero false rejections across 694 verified AgentDojo responses; 353 APPS and 58 Django replays are separate tests. (see [[#^f2]]).
- Microbenchmark added 2.971 ms p50 against 17,796 ms median upstream inference. (see [[#^f3]]).

## Methods and limits

Read title/bylines, abstract, §§6.4,7.4,8limitations and Table8caption; no attack implementation/artifacts inspected or replicated.

## Source and versions

- https://arxiv.org/html/2605.02187v2
