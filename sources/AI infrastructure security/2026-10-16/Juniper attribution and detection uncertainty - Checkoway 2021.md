---
type: "source"
kind: "post"
accessed: "2026-10-16"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Supplier backdoors and post-incident integrity reforms"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "Why didn’t NSA notice when their backdoor stopped working?"
author: ["Checkoway, Stephen"]
issued: "2021-09-04"
publisher: "Stephen Checkoway"
link: "https://checkoway.net/musings/dualec/"
---

# Why didn’t NSA notice when their backdoor stopped working?

**Provenance.** Original commentary read in full. [Bloomberg's September 2 reconstruction](https://www.bloomberg.com/news/features/2021-09-02/juniper-mystery-attacks-traced-to-pentagon-role-and-chinese-hackers) was inaccessible; attribution below is explicitly secondhand.

**Who is behind it.** Lead author of the 2014/2016 technical analyses; expertise in mechanisms does not give access to the intelligence operation.

## Facts
- Checkoway reports Bloomberg's attribution to "Chinese state-sponsored hackers" (opening) and its claim that US government pressure introduced Dual EC (Dual EC in ScreenOS). As of September 2021; repeats journalism, not an official finding or independent attribution. ^f1
- Original ScreenOS Q differed from the NSA standard: "Juniper picked their own value" (Dual EC in ScreenOS). Original technical account, consistent with the 2016 analysis. ^f2

## Views
- Checkoway explicitly does not know when NSA noticed or whether it notified Juniper. He offers alternatives: degraded access with upgrades, no original secret key, protective IKE modes, absent targets or traffic, and workload effects. His preferred explanation is speculative; no measured detection interval. ^v1
