---
type: source
kind: webpage
title: "resume shows stale messages: broken parentUuid chain after context compaction (#46603)"
author: ["pkusnail","bcherny"]
issued: 2026-04-11
publisher: "GitHub / anthropics/claude-code"
link: "https://github.com/anthropics/claude-code/issues/46603"
accessed: 2026-10-15
tier: 3
areas: ["AI infrastructure security"]
topics: ["Agent runtime checkpointing and forensic reconstruction"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Claude Code issue 46603: broken resume history and compaction evidence

## Provenance
Read original metadata-only structural report and the 20 August collaborator response. Later thread comments include broader diagnoses that were not fully audited. Excluded leaked-source-derived explanations. The collaborator response is marked as generated with Claude Code.

## Who is behind it
User pkusnail reports a multiday session; collaborator account bcherny reports a bounded reproduction. Neither underlying transcript nor reproduction was executed by this lane.

## Facts
- Original structural output reports 11,595 lines, 10,549 UUIDs, ten broken parents and "messages_orphaned" of 8,736 (Analysis). Environment: about four days, eight compactions, versions 2.1.96–2.1.101. Original user-provided metadata, dated 11 April 2026; no unauthorized action established. ^f1
- On 20 August, bcherny reported constructing a missing-parent session on 2.1.233/Linux and observing history disappear on resume: "Confirming the resume-side behavior as a bug" (collaborator comment). ^f2
- The same response could not establish whether "current releases still write such gaps during compaction". The confirmed resume failure and alleged compaction writer cause therefore remain separate claims. Original qualification, 20 August 2026; thread read 15 October. ^f3

## Views
- bcherny recommends graceful fallback instead of silently dropping unreachable history. ^v1
