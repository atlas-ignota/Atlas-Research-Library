---
type: source
kind: webpage
title: "NEWS: Isabelle2025-2 supersedes Isabelle2025-1"
author: ["Wenzel, Makarius"]
issued: 2026-01-19
publisher: "Isabelle development mailing list"
link: "https://isabelle.systems/zulip-archive/stream/247542-Mirror.3A-Isabelle-Development-Mailing-List/topic/NEWS.3A.20Isabelle2025-2.20supersedes.20Isabelle2025-1.html"
accessed: 2026-10-15
tier: 3
areas: ["AI security and control"]
topics: ["Failures at formal verification boundaries"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# NEWS: Isabelle2025-2 supersedes Isabelle2025-1

## Provenance
Official replacement-release announcement read; followed [Wimmer’s January 16 report](https://isabelle.systems/zulip-archive/stream/247541-Mirror.3A-Isabelle-Users-Mailing-List/topic/.5Bisabelle.5D.20Isabelle.20build.20alaways.20accepts.20.60sorry.60.html) and checked NEWS.

## Who is behind it
Isabelle maintainer and reporting user; primary regression and repair records.

## Facts
- Release 2025-1 treated batch Isar commands as interactive because of show_results=true, allowing sorry even with quick_and_dirty=false. The replacement announcement says "Command 'sorry' is rejected by" isabelle build again (§General). Original release record, 2026-01-19. ^f1
- The workaround for 2025-1 was "isabelle build -o show_results=false" (§General). Wimmer’s original minimal example is lemma False followed by sorry. Original records, January 16–19, 2026. ^f2

## Views
- Wenzel recommends replacing 2025-1 with 2025-2 (§General). ^v1
