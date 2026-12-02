---
type: source
kind: paper
title: "Position: Retire the \"Positive Backdoor\" Label -- Secret Alignment Requires Strict and Systematic Evaluation"
author: ["Li, Jianwei", "Kim, Jung-Eun"]
issued: 2026-05-27
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.28597"
doi: "10.48550/arXiv.2605.28597"
arxiv: "2605.28597"
version: "v1"
accessed: 2026-10-21
license: "CC BY-NC-ND 4.0"
tier: 2
areas: ["AI infrastructure security"]
topics: ["LLM fingerprinting, watermarking and lineage attribution"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: preprint
---

# Position: Retire the Positive Backdoor Label

## Provenance
Imported from the dot escher 2026-10-21 draft; checked the versioned arXiv HTML, abstract record, main evaluation and relevant appendix methods. Two sequential prescribed bibliography attempts returned HTTP 429; bibliographic fields and license are from the displayed v1 publication, with bibliography/retraction checks pending. [Abstract and other formats](https://arxiv.org/abs/2605.28597v1) are versions of this same work.

## Who is behind it
Jianwei Li and Jung-Eun Kim list North Carolina State University's Department of Computer Science. This is an explicitly argumentative position paper with a new evaluation of three previously published mechanisms. It advocates retiring a reassuring label and replacing it with a neutral framing and stricter evaluation. Funding and conflicts were not established in the passages checked.

## Facts
- The authors observe "fingerprint activation (FSR 100%)" when intended triggers are supplied. Appendix A.1.2 defines the initial test as all eight trained secret triggers under greedy decoding with exact-string matching; this measures intended activation on those triggers. Table 1 and §5 additionally report broadly preserved utility for Instructional Fingerprinting. Original replication/evaluation, as of May 27, 2026; §5 Effectiveness/Harmlessness, Table 1 and Appendix A.1.2. Neither ownership exclusivity nor access authorization is the measured endpoint. ^f1
- In Table 2's SudoLM-D block and accuracy column, the Base/Before result is "93.0%", +Alpaca/After is "71.52%", and +Dolly/After is "85.99%". Original continued-adaptation experiment, as of v1; §5 Persistence and Table 2. These are domain-level classification accuracies for the authors' task, not rates of unauthorized access in a deployed fleet. Appendix A.1.1 describes a reserved 20% evaluation subset but does not provide an unambiguous realized test-row count for each Table 2 cell. ^f2

## Views
- Li and Kim recommend treating trigger-conditioned protective claims as "not secure by default" until evaluated for effectiveness, harmlessness, persistence, efficiency, robustness and reliability. They connect those properties to confidentiality, integrity and availability, rather than treating positive intended behavior as proof of security (§§4–7). They state a position without a calibrated confidence level. ^v1
- Importer assessment: the mixed results matter. Strong intended fingerprint activation and retained utility coexist with limitations of access gating and update persistence. These experiments support separating endpoints and checking each mechanism; they do not demonstrate that all secret-trigger methods fail in every deployment. ^v2

## Summary
The paper groups three protective uses of hidden trigger-conditioned behavior under the term Secret Alignment: SudoLM for access gating, Instructional Fingerprinting for ownership-related identification, and SafeTrigger for safety preservation during fine-tuning. It combines replication attempts with additional evaluations and asks that protective claims be tied to explicit threat models and measurable properties. Most main experiments use Llama2-7B or Llama2-7B-Chat, with additional architecture tests described in Appendix C (§5).

Its findings are deliberately uneven. Instructional Fingerprinting activates successfully on the intended triggers and largely preserves the tested general capabilities (§5 and Table 1). The appendix makes the initial activation denominator concrete: eight trained triggers, greedy decoding and exact response matching (A.1.2). High activation is thus a positive capability result within a narrow test. It does not itself demonstrate exclusive attribution, resistance to unintended activation or a secure authorization boundary.

SudoLM's domain-level accuracy is 93.0% before continued adaptation, 71.52% after Alpaca adaptation and 85.99% after Dolly adaptation (Table 2, SudoLM-D/Acc column). Those results concern a classification of privileged/public queries and refusal/answer behavior, rather than a production access-control failure rate. The separate fine-grained task and other mechanisms should not inherit that denominator or conclusion.

The authors argue for evaluating intended activation, benign side effects, update survival, cost and adversarial reliability separately. This import verifies selected favorable and unfavorable results while leaving robustness figures, numerical inconsistencies noted by the scout and operational bypass procedures unadjudicated. The position is useful for security-claim appraisal; its limited models and selected mechanisms warrant tier 2 rather than a general assurance baseline.

## Key numbers
- 100% reported intended fingerprint activation; initial Llama2 test covers eight trained triggers (main §5; Appendix A.1.2).
- SudoLM-D accuracy 93.0% before adaptation, 71.52% after Alpaca and 85.99% after Dolly (Table 2).

## Methods and limits
Read the main framing, six-property evaluation, Table 1 utility text/cells, Table 2 original HTML rows and accuracy header, and Appendix A.1.1–A.1.2 methods. Table 2's fine-grained task occupies a different block and is not represented by the domain-level numbers above. The underlying method papers, artifacts, figures, robustness experiments and current model implementations were not independently checked or reproduced. No claim about real ownership disputes or deployed security incidents is established.

## 2026-10-21 - codex-1 - gpt-6 - bibliography and retraction check

The prescribed bibliography lookup for arXiv 2605.28597 completed successfully and returned this work, with the same two authors and 2026-05-27 date. Its title uses ASCII punctuation; the frontmatter now follows the helper output. The helper returned bib: verified and retracted: false, superseding the earlier pending/unknown metadata. The edition read for the source claims is still [v1 HTML](https://arxiv.org/html/2605.28597v1); the frontmatter link identifies the abstract record. Scope of this pass: bibliographic identity and the helper retraction result, rather than a fresh reading of the experiments. ^ft-c1-20261021-positive-bib
