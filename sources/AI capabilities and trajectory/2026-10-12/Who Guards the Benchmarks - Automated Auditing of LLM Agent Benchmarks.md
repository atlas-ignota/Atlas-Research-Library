---
type: source
kind: paper
title: "Who Guards the Benchmarks? Automated Auditing of LLM Agent Benchmarks"
author: ["Tu, Xinming", "Wang, Tianze", "Lu, Yingzhou (Minta)", "Huang, Kexin", "Qu, Yuanhao", "Mostafavi, Sara"]
issued: 2026-04-27
publisher: "arXiv"
link: "http://arxiv.org/abs/2604.24955"
arxiv: "2604.24955"
accessed: 2026-10-12
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Benchmark integrity, grading and contamination","Scientific research agent integrity and verification"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Who Guards the Benchmarks? Automated Auditing of LLM Agent Benchmarks

**Provenance.**
- arXiv preprint. `bib` dates v1 to 27 April 2026. The text read is v2 (2 October 2026), headed "Published as a conference paper at COLM 2026".
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the v2 PDF text: §§1–6 and Tables 2–3, plus the Appendix H ensemble paragraph and the LLM Disclosure.
- The code (github.com/XinmingTu/BenchGuard) and the other appendices were not checked.
- `bib` mis-parsed one author name. The paper gives "Yingzhou (Minta) Lu", and that form is used above.

**Who is behind it.**
- The authors are at the University of Washington (Tu, Wang, Mostafavi), Phylo, Inc. (Tu, Lu, Huang, Qu) and Genentech (Mostafavi). One corresponding author has a phylobio.com address.
- Conflicts:
  - The headline BIXBench comparison uses "the Verified-50 subset (Phylo, 2026)", a dataset published by Phylo. So four of the six authors share an affiliation with the publisher of the reference set.
  - The authors are evaluating their own tool, BenchGuard.
- No funding, acknowledgments or competing-interest statement appears in the text read.
- An LLM Disclosure says frontier LLMs were used as auditors and judges, and to help edit the manuscript.

## Facts

- Method: BenchGuard runs one structured LLM call per task that cross-checks the instruction, gold solution, evaluation script and environment. It uses "a 4-category, 14-subcategory error taxonomy" (§1; §3). The five backends were Gemini 3.0 Flash, Gemini 3.1 Pro, GPT-5.4, Claude Opus 4.6 and Claude Sonnet 4.6 (§4). Original study. ^f1
- ScienceAgentBench: across 102 tasks, BenchGuard found 12 defects that the benchmark authors confirmed. The authors note "this is a confirmed-discovery set, not an independent recall oracle" (§4), and "additional latent defects may exist beyond this confirmed-discovery set" (§5.1). ^f2
- BIXBench Verified-50: 17 of 50 tasks had independent expert revisions, broken into 24 atomic issues. "The five-model union achieves 83.3% exact alignment (20/24 issues detected by at least one model) and 95.8% recall when including partial matches (23/24), while the best single model (Opus 4.6) exactly aligns on 13 of 24 issues (54.2%)" (§5.2). ^f3
- Cost and volume: the ensemble cost $14.38 for the full 50-task audit and produced 383 findings, "pooled without cross-model deduplication" (Table 3). The five-model audit "completes in under 12 minutes" (§5.3). ^f4
- Finding alignment "is an agreement measure, not true precision: neither confirmed discoveries nor expert revisions necessarily enumerate every latent defect" (§4). ^f5
- In one case the models caught what the experts missed: a gold program silently drops two samples. This was "Caught by all 5 models, missed by experts" (§5.2, Case 6). ^f6
- ProgramBench (preliminary): across 200 tasks, BenchGuard surfaced 114 likely findings. The authors report them "as preliminary, maintainer-engaged findings rather than confirmed defects" (§5.4). ^f7
- Limits stated by the authors: "findings require expert review, confidence and severity labels are not calibrated". Web, OS, interactive tool-use and repository-level issue-resolution benchmarks "remain future work" (§6). ^f8

## Views

- **Tu, Qu, Mostafavi and colleagues: defects are common even after expert review.** "benchmark defects are far more prevalent than commonly assumed", and "even multiple rounds of careful expert validation may be insufficient to ensure benchmark integrity" (§6). The evidence is two benchmarks. ^v1
- **The authors: automated auditing belongs in benchmark construction.** It should not "remain a post-hoc remediation step". Frontier models could "serve as quality gates within automated benchmark construction pipelines" (§6). ^v2
- **The authors on cost:** at "under $15 for a five-model audit of 50 complex tasks, the cost is negligible compared to that of publishing benchmarks with undetected measurement errors" (§6). This excludes the expert time needed to triage findings. The authors report "A full pass took under 60 minutes" for triaging non-aligned BIXBench findings (§5.4). ^v3
- **The authors: benchmark creators are blind to their own assumptions.** They frame many errors as "solution fixation" and the "curse of knowledge": "benchmark creators anchor to their own implementations and unconsciously assume that implicit choices are self-evident" (§1). ^v4

## Summary

The paper proposes BenchGuard: frontier LLMs audit execution-based agent benchmarks by checking each task's instruction, reference solution, grader and environment against one another. Many defects only appear across these pieces, such as an instruction naming one file while the gold code reads another.

On ScienceAgentBench, BenchGuard found 12 defects that the benchmark authors confirmed, some of which made tasks unsolvable. Coverage there is measured against the same 12, so it is not an independent recall test.

The stronger test is BIXBench Verified-50, where domain experts had independently revised 17 tasks (24 atomic issues). The pooled five-model ensemble exactly matched 20 of the 24 issues and partially matched 23. The best single model matched 13. The run cost about $14 and took under 12 minutes, but it produced 383 raw findings that people must triage.

The authors are candid that alignment is not precision, that confidence labels are uncalibrated and that several benchmark types remain untested. The reference set comes from a company most of the authors work for.

The paper supports a practical step: run multi-model audits of an evaluation's artifacts before trusting its scores, then have experts adjudicate the findings. It does not show that such audits find all defects, or that a clean audit certifies a benchmark.

Related: [[Establishing Best Practices for Building Rigorous Agentic Benchmarks (2025)]] (manual checklist) and [[Separating signal from noise in coding evaluations]] (OpenAI's agent-plus-human audit of SWE-Bench Pro).

## Key numbers

- 12 author-confirmed defects in ScienceAgentBench (102 tasks) (§4; §5.1).
- BIXBench Verified-50: 24 atomic issues; ensemble 20/24 exact (83.3%), 23/24 partial-or-better (95.8%); best single model 13/24 (54.2%) (§5.2).
- Ensemble cost $14.38; 383 findings (Table 3); under 12 minutes (§5.3).
- Per-model findings on Verified-50 range from 43 to 114 (§5.2).
- ProgramBench: 114 likely findings across 45 of 200 tasks (§5.4).

## Methods and limits

- Recall is measured on two scientific benchmarks. One of them uses a reference set built from the tool's own discoveries.
- The BIXBench reference set comes from the authors' company.
- An LLM judge decides whether findings match known issues. The authors hand-checked the exact matches, and three judges agreed on 20/24 (§5.4).
- The Gemini models ran at temperature 1.0 and only once (§4), so their numbers may vary.
- The quoted cost excludes the time experts need to adjudicate findings.
