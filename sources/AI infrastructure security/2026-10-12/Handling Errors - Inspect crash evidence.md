---
type: source
kind: webpage
title: "Handling Errors"
author: ["UK AI Security Institute","Meridian Labs"]
publisher: "Inspect"
link: "https://inspect.aisi.org.uk/handling-errors.html"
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

# Handling Errors

**Provenance.** Agent reading subagent read crash recovery, manual recovery and post-mortem sections on October 12, 2026; official Inspect documentation, undated. On 2026-10-12 the full-text pass checked f1, f2 and v1 against the page; the f1 quote and all section locations match (no corrections), and the Summary, Key numbers and Methods and limits were expanded from the page. Full text: Handling Errors - Inspect crash evidence - Full text.

**Who is behind it.** Inspect maintainers at UK AISI and Meridian Labs; intended recovery behavior, not an independent forensic experiment.

## Facts

- "The sample buffer database is retained for 3 days after the eval process exits." (Manual Recovery). October 2026; original retention specification. ^f1
- Sudden termination can leave the main log at status "started", omitting running/unflushed samples (Overview; Crash Recovery). Same date; original specification. A separate disk buffer can retain those samples. ^f2

## Views

- Maintainers recommend crash recovery using the main log and sample buffer together; confidence unstated. ^v1

## Summary

Normal errors and Ctrl+C preserve completed samples differently from unexpected process death. Partial execution may be recoverable from artifacts absent from the visible .eval file. Manual recovery normally creates a new file, whereas overwrite replaces the original. Library inference: preserve both artifacts before retries, recovery or cleanup.

In more detail, the page separates two failure classes in the Inspect evaluation framework. A runtime error (a Python exception, or an interruption such as Ctrl+C) still ends with a log written at status "error" that holds every completed sample; `eval-retry` then re-runs only the failed samples and writes a new log file rather than overwriting the old one. Options control how many sample errors are tolerated (`fail_on_error`), how often a sample is re-tried (`retry_on_error`, with original errors kept in `error_retries`), whether refusals count as errors, and whether errored samples are scored on partial state. The page itself warns that retries can shift the result distribution, because inputs that trigger a bug get "re-rolled" more often. A crash (out-of-memory, segfault, `kill -9`, power loss) is different: the log stays at status "started" and is missing both unflushed completed samples and samples still running. Those samples live in a separate on-disk sample buffer database, kept for 3 days after the process exits. Recovery merges the incomplete log with the buffer, manually (`inspect log recover`, to a new `-recovered.eval` file unless `--overwrite` is used) or automatically inside `eval_set()`/`eval_retry()`. After automatic recovery the original "started" logs and the buffer are kept for post-mortem use. A newer `--incomplete-action error` option can turn in-progress samples into operator terminations and finalize a recovered log as "success", which also freezes every earlier errored sample. Library inference: whether a crashed run's record is complete depends on when recovery ran and which options were used, so the original log, the buffer and the recovery settings all need to be kept.

## Key numbers

- Three-day buffer retention (^f1); no evidence-recovery success rate reported. Automatic recovery falls back to flushed samples only if "the crash happened more than 3 days ago" (Automatic Recovery).
- Three classes of loss in a crashed log: status left at "started", unflushed completed samples missing, running samples missing (Crash Recovery; ^f2).
- `--incomplete-max`: a value of 1 or more is a count; a value strictly below 1 is a proportion, "so `1.0` means one sample rather than 100%" (Resolving Stalled Samples).

## Methods and limits

Documentation only; no crash test performed. Retained buffers do not establish every external tool effect or remote-service event. The page describes intended behaviour of the current version; recovery with `--overwrite` or `--incomplete-action error` changes the record (replacing the original file or finalizing errored samples), so the recovery options used must be known before a recovered log is relied on (Manual Recovery; Resolving Stalled Samples).
