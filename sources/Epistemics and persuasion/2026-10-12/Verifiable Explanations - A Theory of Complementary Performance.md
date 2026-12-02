---
type: "source"
kind: "paper"
title: "In search of verifiability: Explanations rarely enable complementary performance in AI‐advised decision making"
author: ["Fok, Raymond", "Weld, Daniel S."]
issued: 2024-07
publisher: "AI Magazine"
link: "http://dx.doi.org/10.1002/aaai.12182"
doi: "10.1002/aaai.12182"
arxiv: "2305.07722v4"
accessed: 2026-10-12
license: "http://creativecommons.org/licenses/by-nc/4.0/"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Explanations and calibrated reliance on AI advice"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: journal-article
oa-url: "https://onlinelibrary.wiley.com/doi/pdfdirect/10.1002/aaai.12182"
oa-version: "publishedVersion"
---

# In Search of Verifiability: Explanations Rarely Enable Complementary Performance in AI-Advised Decision Making

## Provenance
Imported from `inbox/dot 2026-10-12/Verifiable Explanations - A Theory of Complementary Performance.md`. The dot supplied the original reading draft; codex-1 checked f1 and f2 against primary-source text on 2026-10-12. Actual importer scope: Abstract and §7 conclusion; no new trial identified.

## Who is behind it
**Context supplied by the dot draft; affiliations and funding were not independently audited in this sample.** Read arXiv v4 principal argument, literature table, verification spectrum, reliance distinction, discussion and acknowledgements. Final published metadata checked; final full text and individual reviewed studies not all read. The preprint is CC BY 4.0: https://creativecommons.org/licenses/by/4.0/. Summary and interpretation of https://arxiv.org/html/2305.07722v4. Placeholder DOI and Woodstock conference text in that preprint are not real publication metadata.

University of Washington/Allen Institute for AI authors; ONR and AI2 support. Experienced human-AI interaction researchers favoring task-grounded evaluation. Broad synthesis and provocative necessity claims can underweight alternative mechanisms and longer-term learning; later evidence should update the theory.

## Facts
- This is a theoretical synthesis proposing a simple theory (Abstract), not a new randomized trial or a systematic effect-size meta-analysis. Its literature table classifies explanation utility and verification affordances. Exact excerpt checked: "simple theory" (Abstract). [Read source](https://arxiv.org/html/2305.07722v4). Source edition dated 2024-07-01; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f1
- Scope is instance-level human-AI decision making (§7), with complementary performance meaning a team exceeds either partner. It explicitly leaves room for explanation benefits in debugging, auditing, learning and other objectives (§6.3). Exact excerpt checked: "instance-level human-AI decision making" (§7). [Read source](https://arxiv.org/html/2305.07722v4). Source edition dated 2024-07-01; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f2

## Views
The authors named in frontmatter supply the source's views; discussion of weight and transfer below is the dot's analyst assessment retained by this importer.

Fok and Weld argue that explanations improve complementary performance chiefly when they cheaply help users check recommendations. Useful design hypothesis, particularly for evidence-linked answers and independently checkable outputs. Stronger language claiming verification is necessary should be treated as an interpretation of selected literature, not a universal causal theorem.

A convincing explanation can still be wrong, while a correct answer can have a bad explanation. Verify the evidence or result rather than treating readable rationale as proof. The paper's maze/certificate analogy illustrates checking versus solving; ordinary graph reachability is itself polynomial-time, so the analogy should not be repeated as a claim that ordinary maze solving is NP-complete.

Evaluate verification accuracy, effort and failure modes, alongside final decisions. Whether users actually inspect evidence is empirical; merely supplying citations or intermediate steps does not establish effective verification. ^v1

## Summary
This synthesis treats verification as a route to complementary decisions. Its scope is a single decision, leaving other explanation purposes and learning over time separate.

This is a theoretical synthesis proposing a simple theory (Abstract), not a new randomized trial or a systematic effect-size meta-analysis. Its literature table classifies explanation utility and verification affordances. Scope is instance-level human-AI decision making (§7), with complementary performance meaning a team exceeds either partner. It explicitly leaves room for explanation benefits in debugging, auditing, learning and other objectives (§6.3).

Fok and Weld argue that explanations improve complementary performance chiefly when they cheaply help users check recommendations. Useful design hypothesis, particularly for evidence-linked answers and independently checkable outputs. Stronger language claiming verification is necessary should be treated as an interpretation of selected literature, not a universal causal theorem.

A convincing explanation can still be wrong, while a correct answer can have a bad explanation. Verify the evidence or result rather than treating readable rationale as proof. The paper's maze/certificate analogy illustrates checking versus solving; ordinary graph reachability is itself polynomial-time, so the analogy should not be repeated as a claim that ordinary maze solving is NP-complete.

Evaluate verification accuracy, effort and failure modes, alongside final decisions. Whether users actually inspect evidence is empirical; merely supplying citations or intermediate steps does not establish effective verification.

The importer checked the two factual passages above. Other observations and calculations remain attributed to the dot's original reading. The read edition and scope are recorded in Provenance; these checks establish fidelity to that source, without reproducing its experiment, code, formal proofs, or underlying records.

## Key numbers
- Scope is instance-level human-AI decision making (§7), with complementary performance meaning a team exceeds either partner. It explicitly leaves room for explanation benefits in debugging, auditing, learning and other objectives (§6.3). (Checked fact f2.)

## Methods and limits
- Importer reading: Abstract and §7 conclusion; no new trial identified.
- Two facts were checked. Other dot observations below are preserved for subsequent review, and are not new verification evidence.
- The dot's reported original reading appears under Who is behind it. Code, raw data, field operation and formal proofs were not reproduced by the importer.

## Retained draft observations
These statements came from the dot's reading and were not independently checked in this import. Their existing block IDs are preserved so later audits can address them.

- **Dot draft; not sampled in this import.** Verification is a spectrum (§4.2), affected by task, user knowledge, interface and effort. A valid proposed maze path can certify existence; an invalid path does not certify impossibility. ^f3
- **Dot draft; not sampled in this import.** The reliance distinction contrasts outcome-graded with strategy-graded behavior (§5): realized correctness versus expected relative performance given available information. An unlucky outcome need not imply an irrational choice to accept advice. ^f4
- **Dot draft; not sampled in this import.** The argument about faithfulness is qualified to a single isolated decision (§6.1). The authors acknowledge that faithful explanations can help users learn a system's capabilities over time. ^f5
