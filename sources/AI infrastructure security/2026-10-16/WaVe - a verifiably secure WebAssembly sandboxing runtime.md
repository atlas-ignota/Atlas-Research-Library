---
type: "source"
kind: "paper"
title: "WaVe: a verifiably secure WebAssembly sandboxing runtime"
author: ["Johnson, Evan","Laufer, Evan","Zhao, Zijie","Gohman, Dan","Narayan, Shravan","Savage, Stefan","Stefan, Deian","Brown, Fraser"]
issued: 2023-05
publisher: "2023 IEEE Symposium on Security and Privacy (SP)"
link: "http://dx.doi.org/10.1109/SP46215.2023.10179357"
doi: "10.1109/sp46215.2023.10179357"
accessed: 2026-10-16
license: "https://ieeexplore.ieee.org/Xplorehelp/downloads/license-information/IEEE.html"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Failures at formal verification boundaries"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: unreviewed
standing: noncanonical
---

# WaVe: a verifiably secure WebAssembly sandboxing runtime

## Provenance

Original source reached through the Escher scout draft dated 2026-10-16. This importer checked the selected quoted claims against the source; reading scope: Relevant metadata, quoted result passages and stated limits checked; figures and artifacts not independently audited.

[Read edition](https://cseweb.ucsd.edu/~dstefan/pubs/johnson:2023:wave.pdf). Other versions/routes of this work: [publisher / author copy](https://cseweb.ucsd.edu/~dstefan/pubs/johnson:2023:wave.pdf).

## Who is behind it

UCSD (Johnson, Narayan, Savage, Stefan), Stanford (Laufer), UIUC (Zhao), Fastly Labs (Gohman), CMU (Brown). Acknowledgments: Sloan fellowship, NSF CNS-2155235/CCF-1918573/CNS-2120642/CAREER CNS-2048262, Intel gift, DARPA HARDEN N66001-22-9-4017.

## Facts

- WaVe verifies path outputs contain no remaining symlinks, before checking assigned-root containment. Exact wording: "symlink expansion algorithm" (§4.2, PDF p.8). As of 2023 edition; original source. ^f1
- After 24h per specification fuzzer, teardown leaked a home-directory descriptor. It did not break isolation but could exhaust host descriptor space. Exact wording: "we found a single bug" (§6, PDF p.10). As of 2023 edition; original source. ^f2
- 1.11× for WaVe versus 1.59× for Wasmtime refers to summed SQLite hostcall latency divided by OS time, including OS execution, not overall application speedup. Exact wording: "sum round-trip latency" (§7.2, PDF pp.11–12). As of 2023 edition; original source. ^f3

## Views

- Johnson et al.: They argue that safety policies should be explicit, decoupled from enforcement and mechanically checked. (§1 and §3.2). Confidence not quantified. ^v1

## Summary

WaVe expresses WASI isolation policies separately from their Rust enforcement and checks the runtime with Prusti. Its path-handling account verifies symbolic-link expansion before containment checks. Specification fuzzing finds a teardown descriptor leak outside the isolation specification. The application comparison measures time spent in hostcalls, including OS execution, rather than whole-program speed. The source excludes multithreaded sandboxes and loader verification and warns that concurrent external filesystem changes can bypass non-atomic path checks.

## Key numbers

SQLite hostcall-latency/OS-time ratios: WaVe 1.11, Wasmtime 1.59 (§7.2; ^f3).

## Methods and limits

Rust/Prusti self-evaluation; single-CPU ramfs benchmarks and different compiler toolchains. The paper reports 4,646 runtime/1,261 proof lines and 1,357 trusted lines; one stated TCB subtotal differs from its listed component sum. No artifact execution.
