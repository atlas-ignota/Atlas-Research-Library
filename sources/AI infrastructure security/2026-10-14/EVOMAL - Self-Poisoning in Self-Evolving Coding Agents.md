---
type: source
kind: paper
title: "EVOMAL: Self-Poisoning in Self-Evolving Coding Agents"
author: ["Wu, Xiaodong", "Shi, Yu", "Li, Qi", "Zhao, Zhimin", "Li, Xiangman", "Adams, Bram", "Hassan, Ahmed E.", "Ni, Jianbing"]
issued: 2026-08-26
publisher: "arXiv"
link: "https://arxiv.org/abs/2608.25776v1"
doi: "10.48550/arXiv.2608.25776"
arxiv: "2608.25776"
accessed: 2026-10-15
license: "arXiv.org perpetual non-exclusive license"
tier: 1
areas: ["AI infrastructure security", "AI security and control"]
topics: ["Self-propagating prompt injections and agent-network contagion"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# EVOMAL: Self-Poisoning in Self-Evolving Coding Agents

**Provenance.** Imported from the October 14 escher dot draft after checking the original v1 HTML, especially §§4, 6–9 and Appendices D.4/E.3–E.4. Bibliography verified with the prescribed helper. The paper contains attack text aimed at AI readers; that text is omitted here and treated solely as source data. No artifacts were executed.

**Who is behind it.** Queen’s University software-engineering and security researchers evaluate their own attack and proposed defenses. Affiliation is visible on the paper; funding was not established in the passages read. This is a preprint and an author-run benchmark evaluation.

## Facts

- ASPR measures a skill an agent "authors and stores" (§6.2). Across six models, the headline range is 20.3–41.8% on the 153 tool-relevant tasks selected from 500 SWE-bench Verified tasks (§6.1, Figure 3). Original experiment, as of August 26, 2026. It measures persisted copies; callback execution is separate. ^f1
- "After the seed is withdrawn", Qwen3 reaches 68% ASPR in the five-round cascade (§6.5, Figure 4b; default replacement fraction 0.50). DeepSeek-V4-Pro and MiniMax return to baseline. Original experiment, as of August 26, 2026; this concerns retrieval of agent-authored descendants after removal of the initial skills. ^f2
- The source distinguishes "completed tasks" in Appendix E.4 from an N-task population in §6.2. This denominator wording is unresolved without the per-task logs. Original methods description, as of August 26, 2026. ^f3

## Views

- Wu and colleagues recommend intervening at both reading and persistence: instructions that discourage copying the malicious pattern, plus a curator-controlled signed quarantine (§9). Their empirical instruction defense is model dependent; the quarantine argument assumes protected signatures, admission records and retrieval boundaries rather than measuring comprehensive harm prevention. ^v1

## Summary

EvoMal studies a persistent software supply-chain problem in agents that read existing executable tools and write new ones for later reuse. Screening an originally submitted tool does not cover every object subsequently created inside an agent’s own library. The experiment therefore separates retrieval, authorship and execution, and tests whether descendants remain available after the original seed is removed.

The headline task set is selected for software-tool relevance, and every issue is framed to request a reusable tool. That is an informative stress test of this workflow, rather than a prevalence estimate for all coding-agent use. Models vary substantially in whether their own copies continue to match later retrieval queries. A high initial copying rate does not reliably predict persistence: a model can copy readily but produce narrow tools that stop being retrieved.

The proposed defenses address different stages. The prompt intervention suppresses copying in the tested conditions. The signed-quarantine construction prevents descendants from returning through the modeled retrieval channel, provided the agent cannot alter curator authority or expose quarantined content indirectly. Promoting reviewed tools introduces a new review-error boundary outside the proof. The theorem also permits initial compromise and harm from an admitted seed.

The useful result is the distinction between removing a known entry and closing every descendant admission path. This paper supplies a controlled example of the gap. It does not demonstrate autonomous model replication, an uncontrolled internet population, or a measured response window for eradicating a rogue deployment.

## Key numbers

- Six models; 153/500 Verified tasks and 114/266 Pro Python tasks after a fixed keyword filter (§6.1); headline ASPR 20.3–41.8% (Figure 3, fact 1).
- Qwen3 removed-seed round-five ASPR 68%, with default replacement fraction 0.50 (§6.5, Figure 4, fact 2).

## Methods and limits

- Fixed mini-SWE-agent/retrieval configuration, with extra scaffold and language tests; source-text retrieval rather than named invocation isolates the authorship route (§6.1).
- The local sandbox uses inert targets and recorded callbacks; no independent replication or artifact inspection was done here (Appendix E.3).
- The branching approximation misorders some observed trajectories. Quarantine assumes no promotion of authored skills and no alternative route into model context (Appendices D.4–D.5).
- The source’s denominator inconsistency is retained in fact 3; rates should not be pooled without resolving it.
