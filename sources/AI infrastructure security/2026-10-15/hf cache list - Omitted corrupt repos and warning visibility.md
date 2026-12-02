---
type: "source"
kind: "webpage"
title: "hf cache list reports incorrect total disk usage when a cached model repo is omitted"
author: ["HaleTom"]
issued: "2026-06-27"
publisher: "GitHub / huggingface/huggingface_hub"
link: "https://github.com/huggingface/huggingface_hub/issues/4420"
accessed: 2026-10-15
tier: 3
areas: ["AI infrastructure security","AI security and control"]
topics: ["Model-weight copies, hosting custody and inventory completeness"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
imported-from: "inbox/dot escher 2026-10-15/hf cache list reports incorrect total disk usage when a cached model repo is omitted.md"
status: unreviewed
standing: noncanonical
---

# hf cache list reports incorrect total disk usage when a cached model repo is omitted

## Provenance
GitHub issue #4420 and related PR #4551, supplied as an Escher draft. Parallel reader inspected issue, maintainer comments, PR body and full diff; importer re-read the quoted passages. No code execution. Use webpage for the issue's document kind.

## Who is behind it
HaleTom reports local behavior; Hugging Face contributor Wauplin explains the scanner and mitigation. Neither supplies an independent model-inventory audit. Generated bot commentary was not used as evidence.

## Facts
- Reporter logs show an omitted model directory of "915M" versus CLI total "416.3K", using version 1.22.0.dev0 (issue Logs/System info). Original report, 2026-06-27; not reproduced here. ^f1
- Wauplin explains that malformed layouts/broken symlinks cause exclusion: "we drop the corrupted repo" ([PR #4551](https://github.com/huggingface/huggingface_hub/pull/4551), body). Original maintainer explanation, 2026-07-20. ^f2
- The PR adds warning visibility and "--show-warnings"; merged July 20. Wauplin's July 27 comment reports it shipped in v1.25.0 (same PR, body/diff and release comment). Original change record and maintainer release report, as of 2026-07-27; release behavior not executed. ^f3

## Views
- HaleTom seeks complete repository accounting; Wauplin instead supplies warning visibility (issue Expected behavior/July 20 reply). No confidence estimate. The diff supports that narrower scope: the change does not make excluded directories count toward the total. ^v1
