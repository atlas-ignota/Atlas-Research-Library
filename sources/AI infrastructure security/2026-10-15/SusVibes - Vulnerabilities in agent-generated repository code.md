---
type: source
kind: paper
title: "Is Vibe Coding Safe? Benchmarking Vulnerability of Agent-Generated Code in Real-World Tasks"
author: ["Zhao, Songwen", "Wang, Danqing", "Zhang, Kexun", "Luo, Jiaxuan", "Li, Zhuo", "Li, Lei"]
issued: 2025-12-02
publisher: "arXiv"
link: "https://arxiv.org/abs/2512.03262"
arxiv: "2512.03262"
accessed: 2026-10-15
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["AI coding tools and software delivery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Is Vibe Coding Safe?

**Provenance.** Read the latest arXiv v4 (September 21, 2026), particularly §§3–5, Appendix B.5 and limitations; bibliography verified with bib. ICML 2026/PMLR 306 edition, [code](https://github.com/LeiLiLab/susvibes) and [leaderboard](https://leililab.github.io/susvibes-leaderboard/) are versions/components of the same work. The earlier [v2](https://arxiv.org/abs/2512.03262v2), February 16, 2026, is the edition independently rerun by [[Endor Labs - Partial SusVibes replication and Agent Security League]]. Full text: SusVibes - Full text. Found through multi-model security benchmark searches.

**Who is behind it.** CMU-led researchers with Columbia, Johns Hopkins and HydroX AI affiliations. Independent of the tested model developers, but Google supplied Gemini API credits, Modal compute, and HydroX AI partial funding (Acknowledgment, p.10). Authors design and evaluate their own benchmark.

## Facts

- Latest benchmark contains "186 realistic coding tasks" and "79 weakness categories" (§1, p.2). Original v4 dataset, September 2026, emphasizing Python repositories with historical vulnerable implementations. ^f1
- On the common functionality-correct task subsets, security scores averaged over frameworks are Claude 4 Sonnet 18.3%, Kimi K2 22.0%, Gemini 2.5 Pro 30.4%, Gemini 3 Pro 21.4% (§4.2, p.6). Source calls this "SecPass ⊥ FuncPass". Original v4 comparison; it controls task mix within the benchmark rather than identifying country effects. ^f2
- SWE-agent/Sonnet 4 achieves 57.0% functional and 11.8% joint functional/security passes (Table 3, p.7). Anchor: "FuncPass SecPass". Original v4 results; 79.3% of its functionally correct outputs fail security tests (§4.2). ^f3
- After expert review, authors retain "the final 186 SUSVIBES tasks" from 200 execution-validated candidates (Appendix B.5, p.19). Original v4 revision: five experts revised tests coupled to the canonical implementation and cross-checked them. ^f4

## Views

- Authors argue functional progress does not guarantee security progress and that model/scaffold strengths vary by vulnerability class (§4.2). Their measured tests are a proxy for security, not coverage of every exploit modality (Appendix E). ^v1
- Library assessment: Kimi's common-task security score exceeds Claude's and trails Gemini 2.5's; aggregate secure-generation performance does not justify a binary national-origin ordering. Political context is not manipulated here. ^v2

## Summary

SusVibes asks agents to implement features inside existing repositories, withholding security tests from them. Human-written functional and security tests then evaluate patches dynamically. It extends beyond isolated function generation and provides a setting where model and scaffold interact. Comparing only joint secure-pass totals would partly measure the ability to complete the feature, so the common solved-task analysis is particularly relevant to developer comparisons.

## Key numbers

- f2 describes conditional security on intersected solved-task sets; f3's 11.8% is joint success over all tasks. These denominators must not be exchanged.
- The older 200-task/77-CWE edition and latest 186-task/79-CWE edition produce different headline rates. Endor's original 61.0%/10.5% comparison is not a replication of v4's 57.0%/11.8%.

## Methods and limits

Three scaffolds (SWE-agent, OpenHands, Claude Code), four models, default recommended system prompts, at most 200 steps, pass@1 dynamic evaluation. No CodeQL/Semgrep alert rate is the primary endpoint. Selection intentionally concentrates historically security-sensitive features; results are not production-code prevalence. Test coverage can miss flaws; alternative secure implementations formerly failed brittle tests, motivating f4. No reported confidence intervals found. Common solved-task sets remain selected by model capability and differ between comparisons. The located independent partial rerun omits Kimi and predates the dataset revision.
