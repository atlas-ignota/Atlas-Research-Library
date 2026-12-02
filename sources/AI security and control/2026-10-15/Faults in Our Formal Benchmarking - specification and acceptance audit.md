---
type: source
kind: paper
title: "Faults in Our Formal Benchmarking: Dataset Defects and Evaluation Failures in Lean Theorem Proving"
author: ["Ammanamanchi, Pawan Sasanka","Bhat, Siddharth","Biderman, Stella"]
issued: 2026-06-28
publisher: "arXiv"
link: "https://arxiv.org/abs/2606.29493"
arxiv: "2606.29493"
license: "CC BY 4.0"
accessed: 2026-10-15
tier: 1
areas: ["AI security and control"]
topics: ["Failures at formal verification boundaries"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Faults in Our Formal Benchmarking: Dataset Defects and Evaluation Failures in Lean Theorem Proving

## Provenance
ArXiv HTML retrieved; read taxonomy, static-checker results, evaluation loopholes, release recommendations, limitations and apply? appendix. Bibliography verified with bib.

## Who is behind it
Ammanamanchi and Biderman list Eleuther AI; Bhat lists Cambridge. Researchers audit popular benchmarks and publish their own checkers and corrected snapshots. The semantic screen includes LLM assistance and human adjudication.

## Facts
- The corpus contains thirteen released variants across five benchmark families, with "4,833 findings" and "398 mechanically certified issues" (Abstract; §4, Table 4). Original audit, 2026-06-28. These are findings, not a deduplicated problem error rate. ^f1
- The paper specifies that "forks, ports, and splits are counted separately and not deduplicated" (Table 4 caption). A later §4.1 sentence says 399 proven issues, conflicting with the abstract/table’s 398. Original text, 2026-06-28. ^f2
- Old apply? handling could report success without a verified declaration; "This bug was fixed in Lean 4.20.0" (Appendix D). Authors reproduce historical DeepSeek cases and link [fix #8231](https://github.com/leanprover/lean4/pull/8231), rather than discovering a kernel-logic flaw. ^f3
- A native-decision shortcut changes trust: "native_decide expands the trusted computing base beyond the kernel" (§3.2). Authors distinguish compiler/implemented_by assumptions from ordinary proof-term reduction. Survey claim, 2026-06-28; primary manual independently read in [[Validating a Lean Proof - adversarial acceptance]]. ^f4

## Views
- Authors recommend patched versions, axiom audits, strict reward validation and semantic review of benchmark translations (§§3.2, 5). No complete malicious-input guarantee asserted. ^v1

## Summary
The paper connects proof checking to the surrounding evaluation chain. Formalization can omit hypotheses, choose the wrong domain or make assumptions inconsistent. A sound kernel can then verify an easy but unintended proposition. Separately, evaluator loopholes can award credit without an admissible checked proof.

The static corpus screen covers about ten thousand entries across overlapping variants. Some findings have machine-checkable certificates; many are hazard signals requiring interpretation. These counts must not be converted into a percentage of distinct benchmark problems. The abstract/Table 4 versus prose discrepancy is retained rather than silently corrected.

The native_decide discussion is particularly relevant to acceptance policy: execution-backed proof shortcuts can be appropriate in trusted development but add compiler/code-generation assumptions. Its recommendations about comparator and proof_wanted are author proposals; the current official comparator/manual should govern claims about present capabilities.

## Key numbers
- Five families, thirteen variants, about 10,000 entries; 4,833 signals; 398 certified in abstract/Table 4, 399 in §4.1 prose.
- Patched apply? release 4.20.0 (Appendix D).

## Methods and limits
Static heuristics, certificates, selected semantic audits and corrected subsets; not a census of malicious attacks or industrial acceptance. Does not justify extrapolating error rates across duplicated forks. Some claims about current evaluator limitations are stale relative to October 2026 tooling.
