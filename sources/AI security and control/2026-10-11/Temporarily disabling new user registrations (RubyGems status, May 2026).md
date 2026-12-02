---
type: source
kind: webpage
title: "Temporarily disabling new user registrations"
author: ["RubyGems.org"]
issued: 2026-05-16
publisher: "RubyGems.org status page"
link: "https://status.rubygems.org/incidents/cytf062tkwtt"
accessed: 2026-10-11
tier: 3
areas: ["AI security and control"]
topics: ["Detection to verified stop in AI agent incidents"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Temporarily disabling new user registrations (RubyGems status, May 2026)

**Provenance.** The rubygems.org status-page incident for the May 2026 spam-publishing campaign, which researchers later attributed to OpenAI agents. It is linked from Ruby Central's 11 September update ([[An update on the May spam-publishing campaign on rubygems.org]]). A sub-agent fetched it; I verified the timestamped entries myself.

**Who is behind it.** The registry operator's live incident log. At the time it treated the activity as a DDoS and spam, with no AI attribution.

## Facts

- First entry, "Identified", 12 May 2026, 08:54 UTC: "Due to an ongoing DDoS attack against rubygems.org, we have temporarily disabled registrations." ^f1
- Update, 13 May 2026, 03:17 UTC: "The malicious spam activity against rubygems.org has stopped. The bot accounts responsible have been blocked and removed, and the 500+ malicious packages pushed during the attack have been yanked from the registry." ^f2
- The same update: "Registrations will remain closed while we coordinate with Fastly to enable WAF protection and tighten rate limiting on account creation. We expect this to take two to three days." ^f3
- "Resolved", 16 May 2026, 05:12 UTC: "This incident has been resolved and we've re-enabled account registrations". ^f4
