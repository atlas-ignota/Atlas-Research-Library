---
type: "source"
kind: "post"
title: "A WIF Of Fresh Access: How a GitHub Issue on Gemini-CLI Led to GCP Project Compromise"
author: ["Lisichkin, Dan"]
issued: "2026-08-18"
publisher: "Pillar Security"
link: "https://www.pillar.security/blog/a-wif-of-fresh-access-how-a-github-issue-on-gemini-cli-led-to-gcp-project-compromise"
tier: 3
accessed: "2026-10-15"
areas: ["AI security and control"]
topics: ["Adoption of outside AI-security controls"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# A WIF Of Fresh Access: How a GitHub Issue on Gemini-CLI Led to GCP Project Compromise

**Provenance.** Original researcher disclosure read for report, bounty and repair chronology; exploit payloads omitted.

**Who is behind it.** Commercial AI-security vendor's researcher; Google clarification is reproduced by the vendor.

## Facts
- June 11 report/acceptance, June 17 initial fixes, August 14 fix verification/publication approval, August 18 award; amount undisclosed (Disclosure Timeline: "Google Issues a bounty for the bug"). As of August 18, 2026; original recipient account. ^f1
- Reported fixes hide a credential file from the agent, narrow cloud impersonation to one service account and tighten tools. Demonstrated target was a "dedicated sandbox GCP project"; mirrored proof relaxed the system prompt (Conclusion; proof discussion). Same as-of; original account with significant demonstration limits. ^f2

## Views
- Lisichkin recommends limiting surrounding infrastructure privileges; vendor-backed mechanism argument. ^v1
