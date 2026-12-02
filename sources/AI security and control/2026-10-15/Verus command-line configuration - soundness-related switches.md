---
type: source
kind: webpage
title: "Verus command-line configuration (source/rust_verify/src/config.rs)"
author: ["Verus contributors"]
publisher: "Verus official repository"
link: "https://github.com/verus-lang/verus/blob/main/source/rust_verify/src/config.rs"
accessed: 2026-10-15
tier: 3
areas: ["AI security and control"]
topics: ["Failures at formal verification boundaries"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Verus command-line configuration (source/rust_verify/src/config.rs)

## Provenance
Current raw configuration source read, especially option descriptions for no-cheating, verification selection, erasure and experimental SMT settings.

## Who is behind it
Verus maintainers’ actual option definitions; primary implementation evidence rather than an independently tested acceptance policy.

## Facts
- --no-cheating is described as "Do not allow assume, admit, verifier::external_body, and assume_specification" (parse_args_with_imports). Original source, accessed 2026-10-15. ^f1
- --no-verify means "Do not run verification"; --no-erasure-check means "Do not run the final erasure check" (same function). Module/function selection can also limit verification coverage. Original source, accessed 2026-10-15. ^f2
- The default backend is Z3, with an experimental cvc5 option; other options disable version checking or permit inline AIR (EXTENDED_KEYS). Supporting exact quote: "cvc5 SMT solver". Original source, accessed 2026-10-15. ^f3

## Views
- Library inference: accepted commands and coverage should come from trusted configuration. --no-cheating is an admission-policy switch, not evidence that the verifier encoding or solver has no soundness bugs. ^v1
