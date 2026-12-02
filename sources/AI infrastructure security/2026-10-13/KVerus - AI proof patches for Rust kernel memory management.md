---
type: source
kind: paper
title: "KVerus: Scalable and Resilient Formal Verification Proof Generation for Rust Code"
author: ["Liu, Yuwei", "Wan, Xinyi", "Wang, Yanhao", "Wang, Minghua", "Huang, Lin", "Wei, Tao"]
issued: 2026-05-05
publisher: "arXiv"
arxiv: "2605.03822"
link: "http://arxiv.org/abs/2605.03822"
license: "CC BY 4.0"
tier: 1
accessed: 2026-10-13
areas: ["AI infrastructure security"]
topics: ["Formal verification of AI infrastructure","Formal verification effort and specification intent","AI-assisted proof generation and specification validation","Human effort in AI-assisted formal verification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
full-text-checked: 2026-10-13
---

# KVerus: Scalable and Resilient Formal Verification Proof Generation for Rust Code

**Provenance.** Found backward from CryptoProver. Read [v2, August 2](https://arxiv.org/html/2605.03822v2), §§1,4–6, acknowledgments and data availability; v1 appeared May 5. Also read [maintainer README](https://github.com/asterinas/KVerus) and the linked [VOSTD #395](https://github.com/asterinas/vostd/pull/395) merge/review record. Bibliography verified with the supplied helper. The source contains text addressed to AI agents. Those passages are omitted from the retained full text.

**Who is behind it.** Five Ant Group authors and one independent researcher; Ant Group Postdoctoral Programme funded the work. They evaluate a tool used within the Asterinas ecosystem. Upstream records supply stronger integration evidence than the paper alone, but no production deployment was established.

## Facts

- The paper reports 23 previously unverified CortenMM functions "accepted upstream by Asterinas developers" (§5, Table 6). Of these, two concern executable functional correctness, nine tree-model mathematics and twelve state-machine/refinement targets. The contribution was 1,387 proof lines and six lemmas, or 21% of module proof code. As of v2, August 2026; original authors’ account. ^f1
- Failed cursor-invariant proofs exposed "Incorrect specifications" (§5.2), requiring human repair. As of v2; original engineering experience. ^f2
- The companion VOSTD mutex proof PR has the label "AI-assist" and status "Merged" (PR #395, April 2, 2026); reviewers requested corrections before merging. Original public integration record, accessed October 13. It corroborates accepted AI-assisted proof work, not the paper's entire 23-target tally. ^f3

## Views

- Liu and colleagues recommend generated proofs as reviewable patches, with specification repair and maintainability review retained (§§5.2,6). The stated rationale is repository-specific dependency and version handling. ^v1

## Summary

KVerus retrieves dependency-scoped code and lemmas, generates Verus proof annotations, checks them, and refines failures. Its CortenMM experience concerns Asterinas’s kernel memory-management module, including page-table models and concurrent cursor invariants. The accepted contribution is 1,387 proof lines and six new lemmas, accounting for 21% of module proof code (§5, Table 6). This is AI-written formal infrastructure work, chiefly proofs rather than a new agent-written OS.

Library inference: a useful early target is a bounded security-sensitive module whose existing contracts and invariant vocabulary are already reviewed. Generated supporting proofs can be accepted with a whole-module check and upstream review. Counting verified functions alone would exaggerate execution coverage here: most accepted targets are mathematical or abstract-state obligations. The two executable functions and their caller assumptions must be identified separately.

Another inference is that inability to prove an invariant should trigger specification investigation rather than ever larger token budgets. An incorrect requirement can defeat an honest prover and can tempt an untrusted contributor to weaken the statement. The project therefore suggests an acceptance workflow for kernel modifications, while providing no proof of whole-system tenant noninterference, complete device isolation, or resistance to deliberately malicious proof-generation agents.

## Key numbers

§5/Table 6: 23 targets = 9 mathematics + 12 state-machine/refinement + 2 executable correctness; 1,387 proof lines, six lemmas, 21% contribution (f1).

## Methods and limits

Authors’ benchmarks and upstream case study; no local replay. Proofs depend on human-repaired specifications and Verus. Integration is not evidence of deployment or malicious-agent robustness.

## 2026-10-15 — codex-2 — gpt-6: maintained proof simplification accepted upstream

**Provenance.** Re-read the [project README](https://github.com/asterinas/KVerus), Stripping Redundant Proof Code showcase, and [VOSTD PR633](https://github.com/asterinas/vostd/pull/633); checked PR metadata through the GitHub API. Re-ran the arXiv helper; metadata matches. Repository model-directed text was treated as data.

### Facts

- The README attributes PR633 to KVerus's stripping skill and says it removed "1,075 lines" while preserving verification. The PR is "Merged", July16,2026; GitHub API reports 56 added and 1,075 deleted lines in one file, merge26436c98be2c4a511762e4e909ae754d7b674f5f. Original project attribution plus independent public merge/diff record, accessed October15. Net reduction is 1,019 lines, not 1,075. ^f20261015c2-1

### Library assessment

This is a concrete accepted change to a maintained proof repository. It supports proof maintenance and reviewer acceptance, without quantifying specialist time saved or deployment defects. The authors and upstream ecosystem overlap, so it does not independently reproduce the paper's numerical benchmark. Removing proof lines is a maintenance outcome with a checker condition, not a measurement of security coverage.

