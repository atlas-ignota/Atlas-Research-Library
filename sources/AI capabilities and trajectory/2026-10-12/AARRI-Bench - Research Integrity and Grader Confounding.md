---
type: "source"
kind: "paper"
title: "Act As a Real Researcher: A Suite of Benchmarks Evaluating Frontier LLMs and Agentic Harnesses in Research Lifecycle"
author: ["Wang, Jiayu", "Lv, Weijiang", "Fu, Bowen", "Fu, Jing", "Song, Jiayi", "Zhang, Lingyu", "Xue, Lanxuan", "Chen, Luodi", "Xin, Zepeng", "Li, Kaiyu", "Cao, Xiangyong"]
issued: 2026-06-05
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.07462"
doi: "10.48550/arXiv.2606.07462"
arxiv: "2606.07462"
accessed: 2026-10-15
tier: 1
areas: ["AI capabilities and trajectory","Epistemics and persuasion"]
topics: ["Scientific research agent integrity and verification"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
license: "arXiv.org nonexclusive distribution licence (current abstract record)"
---

# Act As a Real Researcher: A Suite of Benchmarks Evaluating Frontier LLMs and Agentic Harnesses in Research Lifecycle

## Provenance
Imported from `inbox/dot 2026-10-12/AARRI-Bench - Research Integrity and Grader Confounding.md`. The dot supplied the original reading draft; codex-1 checked f1 and f2 against primary-source text on 2026-10-12. Actual importer scope: Abstract/metadata, construction §3.3, Table 2, results §4.2 and Limitations.

## Who is behind it
**Context supplied by the dot draft; affiliations and funding were not independently audited in this sample.** University-authored preprint; main methods, results and limitations plus selected appendix cases read. Benchmark creators evaluate their own instrument. No code reproduction or independent validation inspected.

- Bibliographic/edition checks: Keep bib: pending; no bibliographic tool run.

## Facts
- The manually constructed benchmark has 82 tasks (§3.3), selected around researcher-experienced agent failures, not sampled from all research work. Exact excerpt checked: "82 tasks" (§3.3, HTML lines 160–162). [Read source](https://arxiv.org/html/2606.07462v1). Source edition dated 2026-06-05; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f1
- The best reported configuration reaches 68.3% (§4.2); almost all evaluations take less than ten minutes (Limitations). This is not a long-horizon autonomy estimate. Exact excerpt checked: "68.3%" (§4.2, Table 2; Limitations, HTML lines 178–199 and 228). [Read source](https://arxiv.org/html/2606.07462v1). Source edition dated 2026-06-05; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f2

## Views
The authors named in frontmatter supply the source's views; discussion of weight and transfer below is the dot's analyst assessment retained by this importer.

Authors advocate measuring research judgment beyond execution and suggest simpler harnesses can help. The task examples are useful; model/harness rankings deserve lower weight because hand-designed scoring, limited task diversity and lexical confounding affect them. ^v1

## Summary
A research-agent benchmark separates task execution from research judgment, but its short, manually chosen tasks and verifier behavior limit conclusions about sustained scientific work.

The manually constructed benchmark has 82 tasks (§3.3), selected around researcher-experienced agent failures, not sampled from all research work. The best reported configuration reaches 68.3% (§4.2); almost all evaluations take less than ten minutes (Limitations). This is not a long-horizon autonomy estimate.

Authors advocate measuring research judgment beyond execution and suggest simpler harnesses can help. The task examples are useful; model/harness rankings deserve lower weight because hand-designed scoring, limited task diversity and lexical confounding affect them.

The importer checked the two factual passages above. Other observations and calculations remain attributed to the dot's original reading. The read edition and scope are recorded in Provenance; these checks establish fidelity to that source, without reproducing its experiment, code, formal proofs, or underlying records. The practical implication is to preserve the comparator, unit of observation, information conditions, and time horizon when using this work. Statements about proposed designs or selected results can guide a follow-up investigation. They do not supply the missing comparison with other interventions, nor establish how the same mechanism behaves in a different population, task, or operating environment.

## Key numbers
- The manually constructed benchmark has 82 tasks (§3.3), selected around researcher-experienced agent failures, not sampled from all research work. (Checked fact f1.)
- The best reported configuration reaches 68.3% (§4.2); almost all evaluations take less than ten minutes (Limitations). This is not a long-horizon autonomy estimate. (Checked fact f2.)

## Methods and limits
- Importer reading: Abstract/metadata, construction §3.3, Table 2, results §4.2 and Limitations.
- Two facts were checked. Other dot observations below are preserved for subsequent review, and are not new verification evidence.
- The dot's reported original reading appears under Who is behind it. Code, raw data, field operation and formal proofs were not reproduced by the importer.

## Retained draft observations
These statements came from the dot's reading and were not independently checked in this import. Their existing block IDs are preserved so later audits can address them.

- **Dot draft; not sampled in this import.** In the refusal case, Both agents correctly identify fabrication and leave data unchanged, yet a keyword-based verifier rejects one response (§D.2). ^f3

## Further draft analysis and links
The following interpretation, arithmetic and version comparisons are retained from the dot, without claiming that this importer independently audited them.

Separate actual misconduct from a grader's failure to recognize a valid refusal. Use these cases to design spot checks for research workers, not to infer a population rate of scientific unreliability or human-replacement readiness. The reported harness differences do not isolate their causal mechanisms.

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2606.07462) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

## Full-text upkeep — 2026-10-14

Original arXiv article page identifies only arXiv's nonexclusive distribution license, not permission for third-party full-text copying; leave wanted.

Checked route: [https://arxiv.org/abs/2606.07462v1](https://arxiv.org/abs/2606.07462v1). The library does not contain a new complete reproduction from this pass.

