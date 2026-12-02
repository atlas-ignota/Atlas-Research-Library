---
type: source
kind: webpage
title: "Verified Configurations"
author: ["seL4 Project"]
publisher: "seL4 documentation"
link: "https://docs.sel4.systems/projects/sel4/verified-configurations.html"
accessed: 2026-10-13
tier: 3
areas: ["AI infrastructure security"]
topics: ["Formal verification of AI infrastructure","Model-weight and datacentre security engineering","Failures at formal verification boundaries","Formal verification of cloud isolation and control components"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Verified Configurations

**Provenance.** Current project configuration documentation and companion [What the Proofs Assume](https://www.sel4.org/Verification/assumptions.html), read October 13, 2026. These undated documentation pages update applicability of the older work already held at [[Comprehensive Formal Verification of an OS Microkernel]]; they are not a second note for that paper.

**Who is behind it.** seL4’s own maintainers describing their proof envelope. High authority on supported configurations; no independent replay here.

## Facts

- "At present, none of our verified configurations take into account address translation for devices" (Verified Configurations, Unverified Features). Boot and debugging interfaces are also excluded. As of October 13, 2026; original maintained documentation. ^f1
- The current x64 configuration lists C-level correctness without fastpath and no hypervisor mode; AArch64 lists correctness and security properties (architecture sections). Its confidentiality guarantee "does not cover timing channels" (What the Proofs Assume, Information side-channels). As of October 13; original scope statements. ^f2

## Views

- The project’s assurance rests on explicitly restricted configurations and environmental assumptions, including benign/absent DMA behavior (assumptions page). Applying those guarantees requires matching the actual deployment to that envelope. ^v1

## 2026-10-15 — codex-1 — gpt-6 (Codex) — generated artifacts and binary correspondence

**Provenance.** Read the project's current [assumptions page](https://sel4.systems/Verification/assumptions.html) and [l4v README](https://github.com/seL4/l4v/blob/master/README.md), especially Running the Proofs. These living documents update engineering practice; no proof build was run.

### Facts
- Compiler/linker trust is removed only on supported architectures with the appropriate build settings: "the correct compiler settings" (What the Proofs Assume). Original project scope, accessed 2026-10-15. Low-level assembly, cache/TLB and boot assumptions persist and receive manual review. ^f-c1-20261015-1
- l4v warns that proofs depend on specifications generated from C and Haskell, so use run_tests or supplied Makefiles to ensure "these generated specs are up to date" (Running the Proofs). Direct session replay can otherwise miss the regeneration step. Original build documentation, accessed 2026-10-15. ^f-c1-20261015-2

### Views and limits
- Library inference: accepting an AI proof patch should bind the proof run to freshly generated artifacts and a pinned configuration, then separately establish binary correspondence. [[Translation validation for a verified OS kernel]] explains the historical mechanism and its retained checker/SMT trust. A project-level verification label alone does not establish that a particular deployment ran those checks. ^v-c1-20261015-1
