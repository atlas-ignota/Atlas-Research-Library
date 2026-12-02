---
type: "source"
kind: "paper"
title: "Defense-as-Skill: Evolving Runtime Guard Skill for Skill-Augmented Agents"
author: ["Yang, Xiaofang","Miao, Ziqi","Qian, Chen","Sui, Dianbo","Shao, Jing","Li, Lijun"]
issued: "2026-09-01"
publisher: "arXiv"
link: "https://arxiv.org/abs/2609.01487"
doi: "10.48550/arXiv.2609.01487"
arxiv: "2609.01487"
edition: "arXiv:2609.01487v2, revised 9 October 2026"
original: "https://arxiv.org/html/2609.01487v2"
accessed: "2026-10-20"
license: "CC BY4.0"
tier: 1
areas: ["AI infrastructure security","AI security and control"]
topics: ["Automatic permission gates and task-scoped authorization"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Defense-as-Skill: Evolving Runtime Guard Skill for Skill-Augmented Agents

**Provenance.** Imported from dot escher's Defense-as-Skill - Evolving Runtime Guard Skill for Skill-Augmented Agents.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Selected primary-source passages described below and whole extracted text scanned for rights. No experiments or replication. Import qualifications: Keep soft-protocol limitation prominent. Do not preserve attacked-task utility numbers, exact adaptive rates, or reviewer denominator claims from the draft without further checks.

**Who is behind it.** Method authors report their own guard-skill evaluation; this is academic/preprint evidence without independent deployment validation or funding verification.

## Facts

- SCOPE-R retains 206 attack-confirmed malicious instances and 43 benign tasks; its split is 95 training,52 ID test,59 OOD test holding out entire C/P risk families. Exact excerpt: "206 attack-confirmed malicious instances and 43 benign tasks" (Abstract; Table 1, split rows). As of 2026-10-09 v 2; Original author report or experiment; not independently replicated. ^f1
- Runtime guard invocation is soft: the host can fail to read, apply or comply with the guard. Exact excerpt: "it does not introduce mandatory runtime enforcement" (AppendixD.1, invocation protocol). As of 2026-10-09 v 2; Original author report or experiment; not independently replicated. ^f2
- Authors report GLM 5 mean ID ASR 0.482→0.104 and OOD 0.606→0.115 in repeated evaluation; these are fractions over attack cases. Exact excerpt: "from 0.482" (Section 5 main-result prose; exact fractional values confirmed in prose). As of 2026-10-09 v 2; Original author report or experiment; not independently replicated. ^f3

## Views

- Yang and colleagues: Runtime guards can be implemented as editable skill artifacts and suppress skill-induced unsafe behavior. Reasoning: The evolved guard reduces benchmark ASR, while explicit invocation helps activate it; the same agent still applies the soft protocol. Confidence/limits: Not quantified. ^v1

## Summary

Defense-as-Skill packages a runtime guard as an installable skill, evolved using feedback from attack traces. SCOPE-R comprises 206 attack-confirmed malicious cases and 43 benign tasks; the 59-case OOD split withholds two known risk families. Main-result prose reports GLM 5 ASR reductions on ID and OOD cases. The crucial enforcement limit is explicit: guard invocation remains a soft instruction, so the host may fail to consult or follow it. Results demonstrate conditional suppression on the authors’ benchmark, rather than mandatory independent enforcement against a rogue agent. Dataset success filtering and narrow held-out families constrain transfer to arbitrary novel attacks.

## Key numbers

- SCOPE-R retains 206 attack-confirmed malicious instances and 43 benign tasks; its split is 95 training,52 ID test,59 OOD test holding out entire C/P risk families. (Abstract; Table 1, split rows).
- Authors report GLM 5 mean ID ASR 0.482→0.104 and OOD 0.606→0.115 in repeated evaluation; these are fractions over attack cases. (Section 5 main-result prose; exact fractional values confirmed in prose).

## Methods and limits

Selected abstract, Section 3.2/Table 1, main-result prose and AppendixD.1–D.2. No artifact execution, table 2 utility alignment, figures or external/adaptive evaluation checked.
