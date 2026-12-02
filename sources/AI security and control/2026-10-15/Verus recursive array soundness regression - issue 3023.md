---
type: source
kind: webpage
title: "Regression: Incorrect wellfoundedness check for arrays"
author: ["dschoepe"]
issued: 2026-10-01
publisher: "Verus official issue tracker"
link: "https://github.com/verus-lang/verus/issues/3023"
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

# Regression: Incorrect wellfoundedness check for arrays

## Provenance
Original public issue, recursive-array proof and closure event read.

## Who is behind it
Verus contributor dschoepe reports and repairs the regression; issue credits AI discovery. Affiliations/funding not established from this page.

## Facts
- Type well-foundedness incorrectly treated array fields as nonrecursive: "non-recursive" (Description). The supplied Box/array recursive type supports a proof with ensures false. Original issue, 2026-10-01. ^f1
- The reporter credits "Discovered by Claude Opus 5.5" (Description). This is attribution by the reporter, not an independent model evaluation. Original issue, 2026-10-01. ^f2
- The defect was closed as completed in PR3034 on October 3, with commit b462dd3 (Activity). Exact linked commit title: "Fix well-foundedness checks for recursive arrays". Original maintenance record, accessed 2026-10-15. ^f3

## Views
- No quantified assurance claim; Library inference is that recursive-type checking remains part of Verus’s trust base. ^v1
