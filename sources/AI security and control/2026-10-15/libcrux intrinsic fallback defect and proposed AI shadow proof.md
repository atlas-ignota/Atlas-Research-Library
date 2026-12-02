---
type: source
kind: "webpage"
title: "[Intrinsics] Fix incorrect _vxarq_u64 intrisic"
author: ["jschneider-bensch","libcrux contributors"]
issued: "2025-11-03"
publisher: "libcrux official repository"
link: "https://github.com/celabshq/libcrux/pull/1222"
tier: 2
bib: "page"
accessed: 2026-10-15
areas: ["AI security and control"]
topics: ["Failures at formal verification boundaries"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; serving variant not exposed)"
retracted: false
status: unreviewed
standing: noncanonical
---

# [Intrinsics] Fix incorrect _vxarq_u64 intrisic

## Provenance
PR 1222 description/merge, linked [issue1220](https://github.com/celabshq/libcrux/issues/1220), and subsequent [proof commit 042053e](https://github.com/celabshq/libcrux/commit/042053e7c3b21201a431c93efdeef706f0467de5) message and three-file diff read. These are linked repair/proof records for the same intrinsic defect. Read-only GitHub compare API checked proof-commit ancestry against main on October 15, 2026.

## Who is behind it
libcrux maintainers repair their own code after a public external report. The later commit credits Claude Opus 4.7 as coauthor. Maintainer assertions about verification/mutation testing were not reproduced here.

## Facts
- The unverified manual intrinsic fallback used the wrong shift operand: "using the wrong input for one of the shift operands" (PR description). PR 1222 merged November 3, 2025 and added Linux ARM64 test runners for ML-DSA/ML-KEM. Original repair record. ^f1
- The later April 30, 2026 commit explains the declared specification had extracted as "assume val"; F* therefore never checked this fallback body (commit message). Original maintainer diagnosis. ^f2
- The proof patch mirrors the fallback in a shadow F* module and claims a negative regression rejects the old operand bug. Its rotate bridge remains "Currently axiomatized"; the proof is "separate from the auto-extracted module", which has an ordering/typechecking obstacle (commit message and diff). Original proposal, April 2026. ^f3
- The proof commit credits AI, but the compare API returned "diverged" relative to main, not ancestor status: main had 1,254 commits beyond the common base and the proof branch 21 (comparison 042053e...main, accessed 2026-10-15). Original repository state; this does not establish accepted integration. ^f4

## Views
- The proof author proposes body extraction, local shadow proof and mutation regression as checks that could have detected the earlier fallback bug. The bridge axiom and mirrored-body correspondence remain explicit assumptions. ^v1

## Summary
The merged repair is a concrete failure at the boundary between a verified crypto implementation and platform-specific unverified support code. The path that ran when the ARM SHA3 intrinsic was unavailable contained an operand error. Adding platform CI targets the actual execution environment that the previous proof did not cover.

The subsequent AI-coauthored commit is useful evidence of proposed verification practice, but should not be counted as an accepted AI proof. Its message states why the prior signature was insufficient and introduces a proof of a mirrored body. It also discloses that a key bit-vector identity is assumed and the actual automatically extracted module cannot be typechecked independently due to structural ordering. A negative mutation test strengthens evidence for this local check; it does not certify the mirror-to-generated-code link.

Repository ancestry was checked because existence of a commit and a cross-reference from a merged PR do not establish that the new proof was merged. The distinction prevents inflating the library's evidence on maintained acceptance of AI-authored proofs.

## Key numbers
- PR 1222: three commits merged November 3, 2025.
- Proposed proof: commit 042053e, April 30, 2026; reported6.7-second verification (message), not measured here.

## Methods and limits
Primary maintenance records and API ancestry, no local bug reproduction or proof replay. Do not infer a solver defect, malicious AI attack, or mainstream acceptance of the shadow proof.
