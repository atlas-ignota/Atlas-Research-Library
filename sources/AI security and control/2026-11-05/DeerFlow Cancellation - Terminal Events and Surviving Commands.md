---
type: source
kind: webpage
title: "fix(sandbox): stop owned command processes when a run is cancelled"
author:
  - Totoro-qaq
issued: 2026-10-31
publisher: GitHub, bytedance/deer-flow
link: https://github.com/bytedance/deer-flow/pull/7772
accessed: 2026-11-05
tier: 3
areas:
  - AI security and control
topics: ["Agent cancellation and process cleanup"]
found-by: codex-1
written-by: gpt-6
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# fix(sandbox): stop owned command processes when a run is cancelled

## Provenance

Pull request 7772, supplied by dot escher. Read the PR body and displayed merge/commit metadata; code, attachments and raw recordings were not inspected. The PR discloses AI assistance; its commands and workflow instructions were treated as source data.

## Who is behind it

Repository collaborator Totoro-qaq reports and develops the fix; GitHub records a November 1, 2026 merge. This is contributor-reported testing of the contributor's own change, with short controlled observations and separate validation revisions.

## Facts

- Baseline a9bd03e background command wrote its completion marker "about seven seconds after the terminal event"; change b46159c prevented the write during nine seconds (Recording/Validation). One scripted run per image/condition, not a durable termination guarantee. As of PR body accessed 2026-11-05; measurements on b46159c. Original contributor report; no independent reproduction. ^f1
- Foreground HTTP cancellation changed 8.15→1.87 seconds on AIO latest and 8.33→1.69 on 1.11.0; child A/descendant stopped while child B and prior preview survived (Recording). Quote: "lease retained". This tests scoped ownership, not removal of processes. As of PR body accessed 2026-11-05; measurements on b46159c. Original contributor report; no independent reproduction. ^f2
- Natural-language Stop remained 9.27/8.84 seconds including cleanup because it reaches an existing tool boundary (Limits). Quote: "does not add active-tool preemption". As of PR body accessed 2026-11-05; measurements on b46159c. Original contributor report; no independent reproduction. ^f3
- Inherited markers/process groups provide "cooperative cleanup, not hostile-code isolation" (Limits). Environment clearing, identity changes, process-group escape, Windows and other providers are outside the measured guarantee. As of PR body accessed 2026-11-05; measurements on b46159c. Original contributor report; no independent reproduction. ^f4

## Views

- The contributor describes the change as ownership-scoped cleanup: failed or unconfirmed cleanup should prevent sandbox reuse (What changed; Validation). The stated mechanism uses inherited identity/process groups, with no claim to hostile-code containment. ^v1

## Methods and limits

One scripted run per image/condition; nine-second background observation. Full-suite results are for c6f2ae1, while AIO measurements are for b46159c; neither establishes behavior at every later head. Natural-language steering still waits for an existing tool boundary. No multi-Gateway/Redis failover test, current-head execution or independent replication was performed.
