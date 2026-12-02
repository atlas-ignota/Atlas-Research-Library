---
type: source
kind: webpage
title: "Model output quality"
author: ["Anthropic"]
issued: 2025-09-09
publisher: "Anthropic Status"
link: "https://status.claude.com/incidents/72f99lh1cj2c"
accessed: 2026-10-16
tier: 2
areas: ["AI security and control"]
topics: ["Serving configuration integrity and behavior incidents"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Model output quality

**Provenance.** Original status page and [JSON](https://status.claude.com/api/v2/incidents/72f99lh1cj2c.json), read directly after the browser could not follow the domain redirect. Distinct from [[Claude Opus degraded quality - August 2025 status record]].

**Who is behind it.** Anthropic’s own incident communication. Status labels are not independent tests of response quality or fleet coverage.

## Facts
- First update: September 9, 00:15:02 UTC, says investigation opened “Last week”, credits community reports, and describes routing August 5–September 4 plus a separate August 26–September 5 Haiku/Sonnet issue (“two separate issues”). Original status text/JSON, as of September 9, 2025. ^f1
- September 12, 18:30:07 UTC adds Opus 3; 18:40:43 says mitigations deployed, “We do not see any ongoing issues”. Original status/JSON, as of September 12. ^f2
- Status closes September 17, 20:38:55 UTC and links the postmortem (“resolved”). Original status/JSON, as of September 17. ^f3

## Views
- The company rejects intentional demand-driven degradation and thanks detailed community reports; neither statement measures all affected traffic. ^v1

## Summary
Library interpretation: an early two-issue explanation can be revised into a three-bug account. Closing a public incident is a communication milestone, not necessarily the final host/platform transition.

## Key numbers
- Calculated: acknowledgement to mitigation report 3 d 18 h 25 m; to closure 8 d 20 h 24 m. Date difference from routing introduction August 5 to acknowledgement September 9 is 35 days.

## Methods and limits
The postmortem later gives Haiku rollback September 4 and does not reproduce Sonnet compiler impact; it also dates Bedrock completion September 18. Preserve the September 9 statement rather than silently replacing its September 5 endpoint or calling September 17 the universal recovery date. Local September 8 press dating can describe this September 9 UTC record.
