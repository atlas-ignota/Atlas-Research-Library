---
type: source
kind: "paper"
title: "Breaking Bad: How Compilers Break Constant-Time Implementations"
author: ["Schneider, Moritz","Lain, Daniele","Puddu, Ivan","Dutly, Nicolas","Čapkun, Srdjan"]
issued: "2025-08-24"
publisher: "Proceedings of the 20th ACM Asia Conference on Computer and Communications Security"
link: "https://doi.org/10.1145/3708821.3733909"
doi: "10.1145/3708821.3733909"
arxiv: "2410.13489"
license: "CC BY 4.0"
tier: 1
bib: "verified"
accessed: 2026-10-15
areas: ["AI security and control"]
topics: ["Failures at formal verification boundaries"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; serving variant not exposed)"
retracted: false
status: unreviewed
standing: noncanonical
---

# Breaking Bad: How Compilers Break Constant-Time Implementations

## Provenance
Final conference PDF, §§3–6,9 and disclosure discussion, read through fetch-source; same work as arXiv2410.13489. DOI verified; Čapkun's diacritic follows the PDF byline. Found through the verified-crypto compilation-boundary search.

## Who is behind it
ETH Zurich security researchers, funded by ZISC and the ETH Future Computing Laboratory (the latter financed by a Huawei donation); independent of the tested libraries. Dynamic empirical analysis, not an audit of all verification claims.

## Facts
- Across eight libraries, 5,716 binaries compiled successfully out of 6,608; 37,818 of 44,604 primitive/build experiments completed (§5). Exact reported count: "5,716". Original experiments, source snapshots March 2023, published 2025. ^f1
- Among successful binaries,429 (7.5%) contained flagged secret-dependent control flow and 368 (6.4%) secret-dependent memory accesses (§5.1). Exact reported share: "429 (7.5%)". These sets can overlap. Original experiment, published 2025. ^f2
- In HACL* P-256 routines, LLVM converted constant-time source bitmask selection into secret-dependent addresses on MIPS/armv7 and branches on RISC-V/x86-i386 (§6.1, Listing2): "LLVM replaces the bitmask operations with four control flow instructions." Original binary analysis, published 2025. ^f3
- The pipeline collects "8 traces for each experiment" (§4). Secret inputs vary while public inputs are held fixed. Original method, published 2025. ^f4

## Views
- Schneider et al. recommend compiler support and analysis of compiled artifacts because source-level defensive idioms can be undone (§§7–9). Qualitative conclusion; they do not demonstrate key recovery for every flagged operation. ^v1

## Summary
The study tests whether common source-level constant-time practices survive ordinary compilation. It varies GCC/LLVM versions, optimization settings and six architectures, executes binaries under dynamic tracing, and compares branch/address behavior across secret inputs. The data show that source-level constant-time intent can fail in the final instruction stream.

HACL* supplies the most relevant verified-code example. A masking idiom implementing conditional movement is recognized by LLVM as selection. Architecture-specific lowering then chooses branches or computes a selected address, reintroducing a secret dependency. The functional output can remain correct while the constant-time property fails: ordinary semantic-preservation compilation is insufficient for this security property.

The headline percentages concern generated builds across all eight libraries, including libraries without HACL*'s formal guarantees. They are not the percentage of verified libraries that fail, and many builds repeat the same source pattern or compiler transformation. The HACL* example is the case-specific evidence.

Tracing is bounded and source-issue filtering imperfect. The authors manually investigate selected findings and acknowledge both missed source defects and over-filtering when they remove affected functions. The result supports checking the deployed binary and its actual compiler settings, rather than treating successful source verification as a proof about arbitrary builds.

## Key numbers
- Eight libraries, six architectures, nine GCC and 14 LLVM versions, up to seven optimization levels (§4).
- 429/5,716 build-level control-flow flags;368/5,716 memory-access flags (§5.1), overlapping.
- March 2023 snapshots; eight traces per primitive/build experiment (§4).

## Methods and limits
Dynamic secret-dependency detection, not exhaustive noninterference verification or demonstrated exploitability. Failed/OOM builds are excluded; libc itself is not traced. Aggregate counts include unverified libraries and correlated builds. No local experiment reproduction.
