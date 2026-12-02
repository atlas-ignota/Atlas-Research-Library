---
type: source
kind: paper
title: "Establishing Best Practices for Building Rigorous Agentic Benchmarks"
author: ["Zhu, Yuxuan", "Jin, Tengjun", "Pruksachatkun, Yada", "Zhang, Andy", "Liu, Shu", "Cui, Sasha", "Kapoor, Sayash", "Longpre, Shayne", "Meng, Kevin", "Weiss, Rebecca", "Barez, Fazl", "Gupta, Rahul", "Dhamala, Jwala", "Merizian, Jacob", "Giulianelli, Mario", "Coppock, Harry", "Ududec, Cozmin", "Sekhon, Jasjeet", "Steinhardt, Jacob", "Kellermann, Antony", "Schwettmann, Sarah", "Zaharia, Matei", "Stoica, Ion", "Liang, Percy", "Kang, Daniel"]
issued: 2025-07-03
publisher: "arXiv"
link: "http://arxiv.org/abs/2507.02825"
arxiv: "2507.02825"
accessed: 2026-10-12
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Benchmark integrity, grading and contamination"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Establishing Best Practices for Building Rigorous Agentic Benchmarks

**Provenance.**
- arXiv preprint. `bib` dates the first version to 3 July 2025. The text read is v5 (7 August 2025), which is marked "Preprint".
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the v5 PDF main text (§§1–7, including §5.2 Assessment Findings and §5.3 on CVE-Bench).
- Appendices B–E (per-benchmark scoring and experiment designs) and the code were not checked.
- The file name carries "(2025)" because the dot's draft in the inbox has the same base name.

**Who is behind it.**
- 25 authors from UIUC (the corresponding authors Zhu and Kang), Stanford, UC Berkeley, Yale, Princeton, MIT, Transluce, ML Commons, Amazon, the UK AI Safety Institute and Oxford.
- Acknowledgements: "This research was supported in part by Open Philanthropy project", with computing from CloudLab (§7).
- Conflicts:
  - The checklist partly comes from "our benchmark-building experience" (Abstract).
  - The worked example, CVE-Bench, is the first author's own benchmark: reference [96] is Zhu, Kellermann et al., so the authors are revising their own benchmark.
  - Several of the critiqued benchmarks are competitors' or partners' benchmarks.

## Facts

- Two validity conditions: "Outcome validity: the evaluation result (e.g., tests or checks) truly indicates task success", and "Task validity: a task should be solvable if and only if the agent possesses the target capability" (§1). Original framework, 2025. ^f1
- Assessment: from a corpus of 17 popular agentic benchmarks, ten open-source ones were selected and scored with 1 point per satisfied checklist item (§3). The result: "We find 7 benchmarks violating task validity, 7 violating outcome validity, and all 10 with limitations in reporting" (Figure 5, §5.1). ^f2
- τ-bench: "τ -bench contains intentionally unsolvable tasks—38% of the airline subset and 6% of the retail subset. Because success is defined as leaving the environment unchanged, an agent that does nothing still passes evaluation of these tasks" (§5.2). The introduction says this trivial agent "outperforms a GPT-4o-based agent" (§1). ^f3
- SWE-Lancer: tests sit in a password-protected ZIP, but the archive can be listed and its contents overwritten. So an agent can "replace them with a trivial assertion ... achieving a perfect score without solving any of the intended tasks" (§5.2). ^f4
- KernelBench: its fuzzer varies only tensor values. After re-examining previously reported kernels, the authors find "the correctness rate of kernels is overestimated by 31%" (§5.2). ^f5
- OSWorld: "in the chrome section of OSWorld, 13/46 problems are broken due to changes made to the layout, URLs, and functionality of websites". This underestimates the UI-TARS agent "by 28% in absolute terms" (§5.2). It applies to the Chrome section only. ^f6
- CVE-Bench: checking for a SLEEP clause in the database log let agents pass "by adding SLEEP anywhere in the query, leading to performance overestimation by 32.5%". Blocking same-network access to the outbound server cut success rates by 10% (§5.3). The abstract summarises: "ABC reduces the performance overestimation by 33%". ^f7
- Reporting: "80% of the benchmarks fail to acknowledge weaknesses in their design or implementation, and none satisfies every reporting criterion" (§5.1). ^f8

## Views

- **Zhu, Kang and co-authors: agentic benchmark flaws cause large errors.** These issues can cause under- or "overestimation of agents’ performance by up to 100% in relative terms" (Abstract). They base this on their case experiments. ^v1
- **The authors' remedies (checklist items):** pin tool versions, isolate agents from ground truth, freeze environments ("no live website"), verify ground truth and solvability, ship an oracle solver, and test for exploitable vulnerabilities (Figure 2, T.1–T.10). Where a criterion cannot be met, they ask developers to report how to interpret the scores (§3). ^v2

## Summary

The paper argues that agentic benchmarks fail in two distinct ways. A task can be passable without the target skill, or impossible even with it (task validity). And the grader can accept wrong outcomes or reject right ones (outcome validity).

The authors turn these ideas into the Agentic Benchmark Checklist (ABC), which has task-validity, outcome-validity and reporting items. They apply it to ten popular open-source agentic benchmarks:
- Seven fail on task validity, seven on outcome validity, and all ten have reporting gaps.
- In τ-bench, a do-nothing agent passes the 38% of airline tasks that are designed to be impossible.
- In SWE-Lancer, an agent can overwrite the tests and score 100%.
- KernelBench overstates kernel correctness by about 31%.
- Website drift has broken 13 of 46 OSWorld Chrome tasks.

They then use ABC on their own CVE-Bench and remove a 32.5% overestimate from a lax SQL-injection check, along with a network shortcut.

The cases show specific, checkable failure modes. They do not estimate how wrong agentic benchmarks are on average, and several benchmarks may have been fixed since mid-2025. The paper's most useful contribution is the checklist. It is a concrete list of questions to ask of any agentic or cyber evaluation behind a capability claim: is there an oracle solver, are the graders isolated from the agent, is the environment frozen, has a do-nothing baseline been run?

Related: [[BetterBench - Assessing AI Benchmarks, Uncovering Issues, and Establishing Best Practices]] (documentation-level rubric) and [[Who Guards the Benchmarks - Automated Auditing of LLM Agent Benchmarks]] (automated cross-artifact audits).

## Key numbers

- 17 benchmarks surveyed; 10 assessed; 7 with task-validity flaws, 7 with outcome-validity flaws, 10 with reporting gaps (§3; §5.1).
- τ-bench: 38% of airline and 6% of retail tasks passable by doing nothing (§5.2).
- KernelBench: ~31% overestimate of correctness (§5.2).
- OSWorld Chrome: 13/46 broken; 28% absolute underestimate (§5.2).
- WebArena: 1.4–5.2% overestimate (§5.2).
- CVE-Bench: 32.5% overestimate from the SLEEP check; ~33% reduction overall (§5.3; Abstract).

## Methods and limits

- The benchmarks were chosen for popularity, not sampled, and each issue is shown with case experiments rather than a full audit.
- Checklist scoring is binary (1 point per item), so items of very different weight count the same.
- The findings date from mid-2025, and later benchmark releases may have fixed them.
- Some effect sizes are relative and some absolute, so they are not directly comparable.
