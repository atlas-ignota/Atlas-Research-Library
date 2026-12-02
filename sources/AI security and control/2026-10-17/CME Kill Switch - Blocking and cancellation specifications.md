---
type: "source"
kind: "webpage"
title: "Kill Switch"
author: ["CME Group"]
publisher: "CME Group"
link: "https://www.cmegroup.com/tools-information/webhelp/globex-credit-controls/Content/Kill-Switch.html"
accessed: "2026-10-17"
tier: 3
areas: ["AI security and control"]
topics: ["Financial trading controls, override and independent verification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Kill Switch

**Provenance.** Original operator documentation found while searching actual exchange stops. Read Primary Features and scope/exclusions. No publication date is shown; this records the documentation accessed 17 October 2026.

**Who is behind it.** The exchange operator describes its own control product. This is an operational specification, with no independent timing benchmark or incident cohort.

## Facts

- The specification states "Blocking takes less than one second" while "cascading cancellations may extend beyond this time frame" (Primary Features). Operator performance claim as accessed 17 October 2026; new-order blocking and completed cancellation have different endpoints. ^f1
- "Mass Quotes will not be canceled" (Primary Features). The same section excludes resting-order cancellation when a market is closed or in the final 30 seconds before open. Original documented scope, accessed 17 October 2026. ^f2

## Views

- CME describes the switch as a risk-control tool for blocking order entry and cancelling scoped resting orders. No claim of observed end-to-end human response or universal cancellation time is substantiated by an empirical sample on this page. ^v1
