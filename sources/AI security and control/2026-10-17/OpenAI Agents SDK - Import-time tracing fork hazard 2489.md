---
type: source
kind: post
title: "Tracing module creates httpx.Client and threading primitives at import time (fork safety hazard)"
author: ["gmaxvl","OpenAI Agents SDK maintainers"]
issued: 2026-02-14
publisher: "GitHub - openai/openai-agents-python"
link: "https://github.com/openai/openai-agents-python/issues/2489"
accessed: 2026-10-17
tier: 3
areas: ["AI security and control"]
topics: ["Agent runtime checkpointing and forensic reconstruction"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Tracing module creates httpx.Client and threading primitives at import time (fork safety hazard)

**Provenance.** Read the original issue and reply, linked PR #2499 and the added regression-test file through GitHub REST. Found from the related-issue trail of #2135.

**Who is behind it.** External reporter gmaxvl; affiliation/expertise not verified. Repository member seratch authored the repair. A reported engineering hazard rather than proof of exploited audit-log suppression.

## Facts

- Original February 14, 2026 report tested SDK “v0.8.3” under Python 3.10 and gunicorn 23.0.0 with preload enabled; it demonstrated “httpx.Client instances created by import: 1” (Debug information; Repro steps). The claimed downstream hazard is inherited connections/locks after fork. ^f1
- [PR #2499](https://github.com/openai/openai-agents-python/pull/2499) merged February 17, 2026 at 01:08:02 UTC, moving tracing bootstrap to “lazy, first-use initialization” (PR body; API merged_at). Original vendor repair record. ^f2
- Added tests assert “client_delta” is zero after import and check lazy, one-time initialization/custom-provider handling (tests/tracing/test_import_side_effects.py). Inspected code, not an executed independent test. ^f3

## Views

- Reporter recommends avoiding import-time construction because pre-fork state can deadlock or become invalid in children. ^v1

## Methods and limits

No quantified lost traces or customer incidents. Reporter’s thank-you reply confirms receipt, not a documented post-fix fork/export test. Merge/closure is established; first packaged release, distribution and independent end-to-end verification were not established.
