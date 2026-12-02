---
type: source
kind: webpage
title: "Security model: lean-eval"
author: ["Lean FRO","lean-eval contributors"]
publisher: "leanprover/lean-eval"
link: "https://github.com/leanprover/lean-eval/blob/main/SECURITY.md"
license: "Apache-2.0"
accessed: 2026-10-15
tier: 1
areas: ["AI security and control"]
topics: ["Failures at formal verification boundaries"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Security model: lean-eval

## Provenance
Complete public SECURITY.md read from the repository’s raw source and saved by fetch-source. This is the legacy comparator/landrun evaluation pipeline as documented on 2026-10-15; distinguish it from newly bundled Lean 4.35 bubblewrap tooling.

## Who is behind it
Maintainers describe their own benchmark security model and tests. The document candidly identifies an unmitigated artifact race, but is not an independent security audit.

## Facts
- The submitter cannot edit the trusted statement, bridge or evaluation settings: "The submitter does not control" Challenge.lean, Solution.lean, lakefile.toml, lean-toolchain, config.json or WorkspaceTest.lean (§1). Original design record, accessed 2026-10-15. ^f1
- Comparison checks transitive constants and axioms; the allowlist is "{propext, Quot.sound, Classical.choice}" (§2). sorryAx and Lean.ofReduceBool are excluded. Trusted definition-hole targets allow body changes subject to their fixed type. Original design record, accessed 2026-10-15. ^f2
- The harness forces nanoda, independently of per-problem configuration: "nanoda is a global requirement, not a per-problem option" (§7.5). Kernel replay, immutable dependency pins, path filtering and sandbox/environment probes are documented. Original design record, accessed 2026-10-15. ^f3
- A child-process/artifact race is explicitly unresolved at the pin: "We have no working exploit" (§3). A substituted olean would still face replay and external checks; comparator #78 is only a proposed namespace-based fix in this snapshot. Original analysis, accessed 2026-10-15. ^f4

## Views
- Maintainers require re-audit and probe reruns for dependency changes; they identify definition-hole adequacy as a human-review obligation (§§5, 7.4). No automated check can establish that the author’s contracts fully constrain the intended implementation. ^v1

## Summary
This pipeline concretely implements the library’s earlier proposal that an untrusted proof contributor should not control the accepted target, axiom policy or toolchain. It builds a trusted challenge and an untrusted submission separately, then checks a generated bridge in replayed environments. Constant-graph comparison protects against changing the meanings behind otherwise matching theorem text. Axiom allowlisting excludes admissions and native-computation assumptions.

The operational checks extend beyond logical terms. Trusted executables are resolved outside writable workspace paths, dependency selectors are pinned, and synthetic probes check that sandboxing and environment filtering actually engage. The document also explains where its own argument stops: writable build outputs and surviving child processes may permit a race before export, although no working exploit is reported and substituted content still has to satisfy logical checks.

## Key numbers
- Three permitted standard axioms.
- Snapshot pins Lean 4.35.0-rc3 and comparator d03acab154d269c06e60e4de7e4cc85deebff94b (§5).
- Five synthetic filesystem-write targets in the sandbox probe (§6).

## Methods and limits
Documentation and linked probe descriptions read; probes not executed. Claims of implemented controls differ from measured adversarial coverage. Shared kernel bugs, exporter/axiom-walk defects, trusted challenge mistakes and the documented race remain relevant. A static pin does not automatically inherit newer upstream fixes.
