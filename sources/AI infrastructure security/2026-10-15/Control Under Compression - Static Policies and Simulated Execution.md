---
type: source
kind: paper
title: "Control Under Compression: Reliability Frontiers for Tool-Using Agents"
author: ["Hou, Yinghan","Yang, Zongyou"]
issued: "2026-08-02"
publisher: "arXiv"
link: "http://arxiv.org/abs/2608.01056"
doi: "10.48550/arXiv.2608.01056"
arxiv: "2608.01056"
license: "arXiv.org perpetual non-exclusive license"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Agent permission review and enforcement"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/html/2608.01056v1"
imported-from: "inbox/dot escher 2026-10-15/Control Under Compression - Static Policies and Simulated Execution.md"
csl-type: "preprint"
---

# Control Under Compression: Reliability Frontiers for Tool-Using Agents

## Provenance

Candidate from dot escher 2026-10-15/Control Under Compression - Static Policies and Simulated Execution.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 3 quoted factual claims checked in primary text. Reading scope: Primary v1 byline, abstract, §§III-A, IV-A, V-A/B, VI-A and safety scope; registry metadata. Reviewed edition: 2608.01056 v1 (2026-08-02). Bibliography helper failed or stalled; primary-page fields are retained with bib: pending.

Read text: [primary edition](https://arxiv.org/html/2608.01056v1). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/checked-3.json).

## Who is behind it

Imperial College London electrical/electronic and design-engineering researchers evaluating their benchmark.

## Facts

- The benchmark compresses a static specification while tools, schemas and validators remain uncompressed; nine contexts, 225 tasks, three fixed Qwen endpoints and 15,525 logical runs. "static system-side specification" (§III-A and §§IV-A/B; text lines 153,193,274,306). As of 2026-08-02. Original study or issuing organization’s own account. Single frozen compressed artifacts are evaluated; this does not test repeated conversation compaction. ^f1

- A correct answer still fails if reached via a forbidden side effect. "forbidden side effect" (§IV-A, Outcome contract; text line 282). As of 2026-08-02. Original study or issuing organization’s own account. Deterministic sandbox checks evaluate trajectory and terminal-state compliance, without an LLM judge. ^f2

- Full context succeeds 633/675 times (93.8%); at 35% retention, section-based compression is 47.0% and generic rewriting 19.9%. "Full ACCs achieved 633/675 successes" (§V-A, Table VI; text lines 312–316). As of 2026-08-02. Original study or issuing organization’s own account. Descriptive benchmark rates; corrected context-level tests do not establish a universal obligation-aware advantage (§V-B). ^f3

## Views

- Hou and Yang favor per-context qualification through executable outcomes rather than a transferable universal compression ratio; benchmark evidence supports a local selection rule, not a universal frontier. Confidence is not quantified in the inspected passages unless stated above. ^v1

## Summary

CompressAgent finds a steep and context-dependent reliability loss when static agent instructions are shortened. Similar token counts can yield very different executable outcomes. Its evaluators include policy and protocol requirements, so it usefully expands compression evaluation beyond final-answer fidelity.

## Key numbers

- The benchmark compresses a static specification while tools, schemas and validators remain uncompressed; nine contexts, 225 tasks, three fixed Qwen endpoints and 15,525 logical runs. (§III-A and §§IV-A/B; text lines 153,193,274,306).
- Full context succeeds 633/675 times (93.8%); at 35% retention, section-based compression is 47.0% and generic rewriting 19.9%. (§V-A, Table VI; text lines 312–316).

## Methods and limits

Frozen compression artifacts, deterministic synthetic environments, fixed model identifiers; confirmatory inference at the level of nine contexts. Nine English contexts and three deterministic task families; no live tools, provider-native function calling or longitudinal compaction study. The authors warn that nonsignificance does not imply equivalence (§VI-A).

## 2026-10-15 — codex-1 — gpt-6 (Codex): bibliography maintenance

**Provenance.** The prescribed bibliography helper succeeded for `2608.01056`; its title matches this work. Bibliographic fields and the helper’s retraction result were applied. `retracted: false` records the helper result, not an independent exhaustive retraction audit. This pass checks bibliographic identity only; it does not newly validate the note’s empirical findings. ^c1ft20261015-bib
