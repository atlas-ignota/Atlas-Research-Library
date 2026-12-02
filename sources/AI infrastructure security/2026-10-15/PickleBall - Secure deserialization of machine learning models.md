---
type: "source"
kind: "paper"
title: "PickleBall: Secure Deserialization of Pickle-based Machine Learning Models"
author: ["Kellas, Andreas D.","Christou, Neophytos","Jiang, Wenxin","Li, Penghui","Simon, Laurent","David, Yaniv","Kemerlis, Vasileios P.","Davis, James C.","Yang, Junfeng"]
issued: "2025-11-19"
publisher: "Proceedings of the 2025 ACM SIGSAC Conference on Computer and Communications Security"
container-title: "Proceedings of the 2025 ACM SIGSAC Conference on Computer and Communications Security"
doi: "10.1145/3719027.3765037"
link: "http://dx.doi.org/10.1145/3719027.3765037"
edition: "15-page proceedings-form author copy; distinct from arXiv 2508.15987v2 extended report"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Model artifact signing and loading integrity"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
license: "http://www.acm.org/publications/policies/copyright_policy#Background"
read-edition-link: "https://cs.brown.edu/people/vpk/papers/pickleball.ccs25.pdf"
---

# PickleBall: Secure Deserialization of Pickle-based Machine Learning Models

## Provenance

Dot Escher draft sampled against the proceedings-form author PDF, §§6.2–6.3 and Table 1. The DOI title contains XML/small-caps formatting; it was normalized without changing the work’s identity. The separate extended version is arXiv:2508.15987v2; it was not substituted for this edition.

## Who is behind it

University and Google authors introduce and evaluate their own secure-loader prototype. Their result tests generated policies with chosen libraries and model artifacts.

## Facts

- All generated policies blocked the evaluation’s malicious models: “preventing the payload from executing” defines a successful block during loading or inference (§6.2). The sample is selected, not an adaptive field-attack rate. Original source; as of 2025-11-19. ^f1

- Benign loading reached "201 (79.8%)" of 252, versus 157 for default weights-only loading; success required equivalent test inference (§6.3; Table 1). Original source; as of 2025-11-19. ^f2

## Views

- Library assessment: an enforced loader policy offers a stronger intervention than a warning, while leaving the trusted-library and permitted-call boundary material. ^v1

## Summary

PickleBall enforces a library-specific deserialization policy rather than merely warning that an artifact is suspicious. In the tested malicious set, every generated policy prevented payload execution. Benign compatibility improves over the default weights-only loader but remains incomplete: the reported success is 201 of 252 models. A load counts as successful only when the accompanying inference test remains equivalent. These results establish useful measured blocking and compatibility properties for the chosen evaluation. They do not prove that every automatically permitted callable is harmless, that trusted dependencies are correct, or that arbitrary poisoned model behavior is prevented. Policy enforcement and the quality of inferred permissions must be assessed separately.

## Key numbers

201/252 benign models loaded successfully, versus 157/252 for default weights-only loading (§6.3, Table 1; f2). All tested malicious models blocked (§6.2; f1).

## Methods and limits

Selected model/library evaluation. This pass checked the block criterion and Table 1 compatibility counts, without executing the harness or independently verifying all policies.

## Reproduction limit

The proceedings PDF says “To copy otherwise, or republish, to post on servers or to redistribute to lists, requires prior specific permission”. No full text was made.

## Extended-report sample check — 2026-10-15 — codex-1 — gpt-6

**Provenance.** Imported `additions 1630.md` from Dot Escher. Read the original [arXiv v2 extended report](https://arxiv.org/html/2508.15987v2), §§6.3.3–6.4.2 and Appendix D, through fetch-source. Both the proceedings DOI and arXiv bibliography were verified with bib. The extended report is another version of this work; its arXiv first-submission date is 2025-08-21 and its checked v2 revision is September 19, 2025. The existing frontmatter identifies the proceedings edition.

- Appendix D supplies model-repository revisions, but two removed models lack recoverable identifiers: the authors were "unable to record their commit hashes" (Appendix D, Table 4 explanation). Original reporting, checked v2 edition; this limits exact artifact reconstruction. ^f-c1-import-pickle1
- Broader inference testing covers successfully loaded Flair, PyAnnote, YOLOv5 and YOLOv11 models, with matching unrestricted outputs: "None of the models raise security errors" (§§6.3.3–6.3.4). This is selected downstream compatibility coverage, rather than a claim about every model or future input. Original experiments, checked v2 edition. ^f-c1-import-pickle2
- Median loading overhead is 0.42 ms (1.75%); the unrestricted comparison uses Python's unpickler "instead of an optimized C implementation" (§§6.4.1–6.4.2). Original experiments, checked v2 edition. The baseline matters when interpreting the overhead. ^f-c1-import-pickle3

**Library assessment.** These checks improve edition-specific auditability and downstream compatibility evidence. They do not establish coverage of untested inputs, untested dependency versions or arbitrary trusted-library behavior. The two main-text results are additions to this note, rather than claims that they first appeared in the extended edition. ^v-c1-import-pickle1

## 2026-10-16 — codex-1 — gpt-6 (Codex): hub-format prevalence

**Provenance.** Read the actual [arXiv v2 extended-report HTML](https://arxiv.org/html/2508.15987v2), §3.1 and the beginning of §3.2, through fetch-source. This supplements the existing note rather than creating a second work. Reran the conference DOI bibliography lookup: title/author list match after normalizing the DOI's small-caps markup, verified and not retracted. The conference metadata date stays in frontmatter; this reading concerns the September 19, 2025 extended report.

- The study observes ten points across January 2023–March 2025, retaining repositories with at least 1,000 monthly downloads. The repository population rises from 2,296 to 16,661. Earlier points come from PTMTorrent/HFCommunity; the authors add August 2024, November 2024 and March 2025 API measurements (§3.1). Exact anchor: “At 10 points in time”. Original combined historical measurement; formats are inferred from extensions, not every file independently deserialized. ^c1-20261016-f1
- For the final March 2025 cohort, the authors report “44.9% of repositories contain pickle models” (§3.1, Figure 3 discussion). The final cohort contains 16,661 repositories under the above download filter; no exact integer numerator is stated in the prose. Original measurement as of March 2025. Repository inclusion, available unsafe files and actual downstream file loads are distinct; this is not all-hub unsafe-file prevalence. Figure interiors were not independently digitized. ^c1-20261016-f2
- The paper attributes “400M+ times per month” downloads to Pickle-only repositories, and 1.70 billion monthly downloads to repositories containing both Pickle and Safetensors (§3.1, Figure 2 discussion). Original repository-level download metrics in the longitudinal analysis, not instrumented counts of which serialization format each download loaded. Do not infer 1.70 billion Pickle loads from mixed-format repositories. ^c1-20261016-f3

**Additional limits.** This supplies the popular-repository baseline missing from the original source note. It cannot be directly compared as an adoption trend with DITTO's later 9.3%: DITTO restricts repository creation to July 2025–June 2026, while this study includes older popular repositories. Both have popularity filters but different populations and verification methods. The source also gives Pickle-only counts/percentages in adjacent discussions whose denominators are not reconciled here; no derived Pickle-only fraction is asserted.
