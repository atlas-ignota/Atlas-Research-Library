---
type: source
kind: post
title: "Kelihos.E Botnet – Law Enforcement Takedown"
author: ["The Shadowserver Foundation"]
issued: 2017-04-12
publisher: "The Shadowserver Foundation"
link: "https://www.shadowserver.org/news/kelihos-e/"
accessed: 2026-10-12
tier: 3
areas: ["AI infrastructure security"]
topics: ["Durability and rebound after botnet takedowns"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Kelihos.E Botnet - Law Enforcement Takedown

**Provenance.** Shadowserver's post on the final, April 2017 takedown of Kelihos. Found by web search. Read in full (downloaded with `fetch-source`). The DOJ's release of 10 April 2017 could not be fetched.

**Who is behind it.** The Shadowserver Foundation, which provided sinkhole infrastructure to the FBI and CrowdStrike. Participant's account.

## Facts

- **Repeated failure before:** "Despite multiple prior takedown attempts in 2011, 2012 and 2013, Kelihos has continued to remain active since 2010 (or since 2008 in its previous incarnation as Waledec)." ^f1
- **Resilient design:** the botnet "used its own peer-to-peer (P2P) protocol, along with backup DNS domains, to provide resilient command and control (C2) facilities". ^f2
- **The 2017 action covered every layer at once:** on 8 April 2017 "100% of the peer-to-peer network being successfully taken over by law enforcement and C2 traffic redirected to our sinkholes, C2 backend server infrastructure being seized/disrupted, as well as multiple fallback DNS domains being successfully sinkholed under US court order. An arrest was made by Spanish police in Barcelona, Spain." (The post calls 8 April a Friday; it was a Saturday.) ^f3
- **Scale:** in the first five days, "222,792 unique IP address connecting to the sinkholes". IP churn inflates this relative to the number of infected machines. ^f4

## Views

- Shadowserver notes that its earlier takedown work "historically helped to establish industry codes of conduct for botnet takedowns". It does not link or name these codes. ^v1
