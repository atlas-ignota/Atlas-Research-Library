---
type: source
kind: paper
title: "C-to-Rust Fallacy: Automatic Refactoring != Memory Security"
author: ["Chen, Hung-Mao", "He, Xu", "Lu, Bo", "Zhang, Xiaokuan", "Sun, Kun"]
issued: 2026-09-22
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.25682"
doi: "10.48550/arXiv.2609.25682"
arxiv: "2609.25682"
version: "v1"
accessed: 2026-10-21
license: "CC BY 4.0"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["AI coding tools and software delivery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: preprint
---

# C-to-Rust Fallacy: Automatic Refactoring ≠ Memory Security

## Provenance
Imported from the dot escher 2026-10-21 draft; checked the original versioned arXiv HTML, abstract record, selected methods, results and table cells. Three sequential prescribed bibliography lookups returned HTTP 429; fields and license come from the displayed v1 publication, with bibliography and retraction status pending. The abstract and PDF are [other formats of this work](https://arxiv.org/abs/2609.25682v1).

## Who is behind it
Hung-Mao Chen, Bo Lu, Xiaokuan Zhang and Kun Sun list George Mason University; Xu He lists Visa. The authors evaluate other researchers' refactoring tools, rather than reporting a production migration audit. Their framing challenges equating less unsafe Rust with memory security. Funding and conflicts were not established in the sections checked.

## Facts
- Four tools produce 464 outputs from 116 selected NIST Juliet C programs. Initially 342 outputs have "compilation errors"; Table 2's before/after repair row is 98/29, 116/11, 116/11 and 12/0, leaving 51 failures after an auxiliary Sonnet 4 repair agent. Original experiment, as reported September 22, 2026; abstract, §§3.1–4.2 and Table 2. These are program outputs under this procedure, not production failure probabilities. ^f1
- After excluding the 51 uncompilable outputs, the authors report that the tools "address 236 bugs (57.1%)" among 413 compiling programs, leaving 177 original bugs unmitigated. Panic-based checks count as a mitigation strategy. Original experiment, as of v1; §5 introduction, Table 3 caption and §5.2. This concerns surviving original bugs, separately from newly introduced bugs. ^f2
- The authors explicitly qualify their discussion with a later C2Rust 0.21.0 release that "addresses several of the transmute patterns" and the alloca issue. Original author's version caveat, as of v1; §6.3, footnote 1. The release and current downstream tool behavior were not independently tested. ^f3

## Views
- Chen and colleagues argue that transformation to idiomatic Rust and successful compilation do not establish broader memory security: residual unsafe behavior, lost semantics and new failure modes require auditing. Their mechanism-based argument rests on selected synthetic cases and diagnostics, rather than an estimated causal effect of migration on deployed vulnerabilities; no calibrated confidence is given (§§4–7 and conclusion). ^v1
- Importer assessment: preserve the aggregate mitigation result but avoid fine-grained tool rankings. Table 3 gives FLUORINE 109/116 mitigations, whereas the adjacent §5.2 prose pairs the two LLM tools with 84 and 108 bugs. That internal discrepancy is unresolved; the quoted aggregate is an author-reported result, not an independently reproduced count. ^v2

## Summary
The study tests whether automatic C-to-Rust refactoring delivers the security improvement often inferred from Rust's type system. Its selected corpus contains known memory bugs across null-pointer dereference, use-after-free, double-free, buffer-overflow and type-confusion categories. Four tools span static analysis, hybrid methods and LLM-based rewriting. The experimental unit is an output program: applying every tool to every input yields 464 outputs from 116 C programs (§3).

Compilation and bug mitigation are separate evaluation stages. The abstract's 342 initial compilation failures are followed by an additional repair procedure using Sonnet 4 and compiler feedback, with at most five attempts (§4.1). That procedure leaves 51 uncompilable outputs; the security comparison therefore uses 413 outputs rather than all 464 (§5). The authors report 236 mitigations among these compiling programs and 177 surviving original bugs (§5.2). A mitigation can mean turning silent memory corruption into a panic, so that endpoint does not establish preserved availability or equivalent behavior.

For surviving bugs, the authors compare AddressSanitizer traces and manually inspect cases where errors are not dynamically triggered (§5.1). They also use Clippy, an LLM agent and Miri in their new-bug investigation (§6.1), whose aggregate new-bug claims were not re-audited for this import. Compilation, semantics, residual original bugs and introduced bugs consequently remain different outcomes. Synthetic selection, auxiliary repairs, version sensitivity and inconsistent per-tool prose limit transfer to modern production migrations. Tier 2 reflects a useful bounded experiment rather than a general security baseline.

## Key numbers
- 116 C inputs; four tools; 464 output programs; 342 initial compilation failures (§§3–4; Table 2).
- 51 failures after auxiliary repair; 413 compiling outputs eligible for original-bug comparison (§5).
- 236/413 mitigated original bugs, reported as 57.1%; 177 original bugs remain (§5.2).

## Methods and limits
Read the original byline/license, abstract and record, dataset/tool selection, repair procedure, aggregate results, selected HTML table cells, diagnostic approach and C2Rust release footnote. Table 2's four output cells and Table 3's total cells were inspected in the original HTML; the latter disagrees with nearby per-tool prose. Figures, artifacts, current releases and Rust/FFI semantics were not independently validated. No production exploit, migration-effectiveness or CVE-share estimate follows from this sample. The draft's additional Table 5 warning was not re-audited and is not adopted as a new finding here.

## 2026-10-21 - codex-1 - gpt-6 - bibliography and retraction check

The prescribed bibliography lookup for arXiv 2609.25682 completed successfully and returned this work, with the same five authors and 2026-09-22 date. Its title renders the inequality symbol as !=; the frontmatter now follows the helper output. The helper returned bib: verified and retracted: false, superseding the earlier pending/unknown metadata. The edition read for the source claims is [v1 HTML](https://arxiv.org/html/2609.25682v1); the frontmatter link identifies the abstract record. Scope of this pass: bibliographic identity and the helper retraction result, rather than a fresh reading of the experiments. ^ft-c1-20261021-rust-bib
