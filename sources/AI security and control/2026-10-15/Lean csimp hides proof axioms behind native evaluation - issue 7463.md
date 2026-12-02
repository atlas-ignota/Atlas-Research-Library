---
type: source
kind: webpage
title: "@[csimp] can be used to smuggle axioms and unsafe into a proof"
author: ["Wieser, Eric"]
issued: 2025-03-12
publisher: "Lean official issue tracker"
link: "https://github.com/leanprover/lean4/issues/7463"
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

# @[csimp] can be used to smuggle axioms and unsafe into a proof

## Provenance
Original issue’s source reproducer and expected/actual axiom reports read.

## Who is behind it
Lean contributor Eric Wieser reports an axiom-reporting trust limitation; official tracker labels it low priority. No measured adversarial deployment.

## Facts
- In Lean 4.17.0, a csimp lemma proved using an inconsistent axiom substitutes a wrong compiled definition; native_decide then proves one = 2. Its dependency report shows only "[Lean.ofReduceBool]" instead of also cheating/sorryAx (Steps to Reproduce). Original issue, 2025-03-12. ^f1
- Wieser states that replacement-proof axioms are "not being propagated through" native_decide (Description). The page remains open in the accessed snapshot. Original issue/status, accessed 2026-10-15. ^f2

## Views
- Reporter asks that trust warnings include csimp as well as implemented_by/extern (Additional Information). ^v1
