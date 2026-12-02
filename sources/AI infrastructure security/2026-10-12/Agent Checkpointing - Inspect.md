---
type: source
kind: webpage
title: "Agent Checkpointing"
author: ["UK AI Security Institute","Meridian Labs"]
publisher: "Inspect"
link: "https://inspect.aisi.org.uk/checkpointing.html"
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

# Agent Checkpointing

**Provenance.** Agent reading subagent read checkpoint flow, paths and limitations; root checked exclusions. Accessed October 12, 2026; requires Inspect's development version. On 2026-10-12 the full-text pass checked f1–f3 and v1 against the page; all quotes and section locations match (no corrections), and the Summary and Key numbers were expanded from the page. Full text: Agent Checkpointing - Inspect - Full text.

**Who is behind it.** Runtime maintainers; resilience documentation, not forensic validation.

## Facts

- Three saved classes cover agent state, sandbox files and sample history, but "Checkpointing does not save arbitrary in-memory process state, running tools, or other external side effects." (Overview). October 2026; original specification. ^f1
- For uncommitted orphan snapshots, "resume discards them automatically" (Checkpoint Flow). Same date; original documented deletion. ^f2
- By default, successful completion removes checkpoints: "deleted once" the evaluation succeeds (Recovery; Configuration). Same date; original documented deletion. ^f3

## Views

- Inspect treats checkpoint failure as tolerable by default: the sample keeps running (Limitations). No quantified reliability claim. ^v1

## Summary

Registered agent state, configured sandbox files and sample history are persisted for recovery. Restored sandboxes are fresh; live RAM, sockets and daemons do not resume. Home-directory defaults exclude .cache. Library inference: preserve omitted paths, process state and orphan artifacts independently before recovery.

In more detail, the page documents an opt-in feature of the Inspect evaluation framework (development version only) that periodically saves each sample's progress so a long evaluation can resume mid-sample after a crash. Checkpoints fire only at agent turn boundaries, on a turn, time, token (default 500K tokens) or manual trigger, so a long tool call delays the next checkpoint. Each checkpoint writes host-side context (tracked agent state, events, store), backs up configured sandbox paths (incremental, encrypted restic by default, or an unencrypted tar archive), and becomes usable only once a `ckpt-NNNNN.json` record is written; partial cycles leave orphan snapshots that resume deletes. On retry, Inspect runs the sandbox setup script in a fresh container, restores only the captured paths and rehydrates events under a synthesized `prior_run` span in a new `.eval` log, so the resumed log is a reconstruction rather than the original timeline. The restore step refuses device, fifo and socket nodes, setuid files and out-of-path links, and re-owns files under an automatically captured home directory. Explicit `sandbox_paths` replace the home-directory default entirely, and `.cache` directories are always excluded. Checkpoints are deleted after a successful run unless `retention="retain"` is set, and failed checkpoint attempts are by default only logged while the sample keeps running. Custom agents must call `tick()` and register state with `cp.track`; anything not registered is not saved.

## Key numbers

- Three saved classes (^f1). Turn-boundary collection can wait for an entire tool call (Limitations).
- Default trigger: 500K tokens (Basic Usage; Configuration table, `trigger`).
- Default `max_sandbox_snapshot_bytes`: 4 GiB per transfer, "not a total repository storage budget" (Configuration table).
- `max_consecutive_failures` defaults to `None` (unlimited tolerance); `0` makes any single failure fatal (Configuration table; Limitations, v1).

## Methods and limits

Development feature requiring scaffold support; no acquisition-completeness measurement. Restoration may normalize file ownership (Sandbox Paths, "What can be restored"). Undated page describing intended behaviour; no tests or failure rates are reported, and the archive strategy stores captured sandbox data as plaintext (Snapshot Strategies).
