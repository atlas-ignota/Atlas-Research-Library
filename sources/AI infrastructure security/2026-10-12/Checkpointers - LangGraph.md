---
type: source
kind: webpage
title: "Checkpointers"
author: ["LangChain"]
publisher: "LangChain documentation"
link: "https://docs.langchain.com/oss/python/langgraph/checkpointers"
accessed: 2026-10-12
tier: 1
areas: ["AI infrastructure security"]
topics: ["Agent runtime checkpointing and forensic reconstruction"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Checkpointers

**Provenance.** Agent reading subagent read state/history, durability and replay sections; root checked durability. Undated official LangGraph documentation, accessed October 12, 2026. Contains navigation text aimed at AI readers; that text is excluded. On 2026-10-12 the full-text pass checked f1–f3 and v1 against the Checkpointers page and f4 against the separate Persistence page; all quotes match, and one location was made more precise: f4 now points to the Persistence page's "Troubleshooting common issues" entry "MemorySaver does not persist between restarts" (the quoted text applies to both `MemorySaver` and `InMemorySaver`). The Summary and Key numbers were expanded from the page. Full text (Checkpointers page only; AI-directed lines left out): Checkpointers - LangGraph - Full text.

**Who is behind it.** Framework producer; behavior documentation, not a forensic acquisition experiment.

## Facts

- Exit-mode persistence means "intermediate state is not saved" (Durability modes). October 2026; original specification. Async writes can also be lost at crash. ^f1
- Sync mode "writes every checkpoint before continuing execution" (same section). Same date; original specification. ^f2
- State editing creates a "new checkpoint", preserving the original (Update state). Same date; original specification. ^f3
- RAM-backed MemorySaver loses every checkpoint at restart: "When the process restarts, all checkpoints are lost." ([Persistence](https://docs.langchain.com/oss/python/langgraph/persistence), Troubleshooting common issues: "MemorySaver does not persist between restarts"). Same date; original specification, not a claim about persistent backends. ^f4

## Views

- LangChain presents durability modes as performance/consistency choices; no quantitative forensic confidence. ^v1

## Summary

History exposes state, writes, timestamps, IDs, parents, errors and interrupts. Replay reexecutes later model/API calls. Library inference: preserve history before replay creates a second chronology.

In more detail, the page explains how LangGraph's checkpointers persist graph state. A checkpoint is a `StateSnapshot` taken at each super-step boundary and filed under a thread ID; without a thread ID nothing is saved. Within a super-step, each finished node's output is also written as a "pending write", so a failure in one node does not force completed siblings to re-run, although these task writes are not full checkpoints. The history for a thread is returned newest first, and each snapshot carries its values, next nodes, config IDs, metadata (source "input", "loop" or "update", node writes, step counter), an ISO 8601 creation time, a link to the parent checkpoint and task records with errors and interrupts. Editing state with `update_state` adds a new checkpoint (metadata source "update") rather than altering the old one, and replay from an older checkpoint re-runs every later node, including LLM and API calls. How much survives a crash depends on the durability mode: "exit" saves only when the run ends, "async" may miss checkpoints if the process dies, and "sync" writes each checkpoint before continuing. Storage depends on the chosen library: in-memory (`InMemorySaver`, for experimentation), SQLite, Postgres, MongoDB or Azure Cosmos DB, with optional AES encryption. A beta `DeltaChannel` feature stores only increments, so its state must be rebuilt from the chain of earlier writes; the page warns that pruning, thread copies or a broken lookup by checkpoint ID can make those channels rebuild as empty "silently, with no error". Library inference: an investigator needs to know the backend, durability mode, encryption key handling and any pruning or delta-channel use before treating a checkpoint history as complete.

## Key numbers

- Three durability modes (Durability modes; ^f1–f2).
- The two-node example run leaves "exactly 4 checkpoints" (Core concepts, Super-steps); history steps run from -1 (input) to 2 (Get state history).
- `DeltaChannel` makes checkpoint blobs "O(1) per step instead of O(N)" for accumulating channels; requires `langgraph>=1.2`, in beta (Optimize checkpoint storage; Delta channel support).

## Methods and limits

Configured graph state is not arbitrary process memory. Storage backend and durability mode determine survival; persistent storage still needs independent integrity verification. Undated vendor documentation of intended behaviour; no tests, loss rates or crash experiments are reported. Delta-channel state can be lost silently if write rows are pruned or lookups by checkpoint ID fail (Delta channel support).
