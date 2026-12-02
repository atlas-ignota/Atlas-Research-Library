---
type: source
kind: post
title: "Kelihos/Hlux botnet returns with new techniques"
author: ["Garnaeva, Maria", "Kaspersky Lab"]
issued: 2012-01-31
publisher: "Securelist (Kaspersky)"
link: "https://securelist.com/kelihoshlux-botnet-returns-with-new-techniques/32021/"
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

# Kelihos-Hlux botnet returns with new techniques

**Provenance.** Kaspersky's analysis of the Kelihos variant that appeared right after the September 2011 Microsoft–Kaspersky takedown. Found by web search. Read in full (downloaded with `fetch-source`).

**Who is behind it.** Maria Garnaeva, a Kaspersky malware analyst. Kaspersky had helped run the first takedown, so it is assessing the failure of its own operation.

## Facts

- **Return within days:** "Our investigation revealed that the new version appeared as early as September 28, right after Microsoft and Kaspersky Lab announced the neutralization of the original Hlux/Kelihos botnet." ^f1
- **Re-keyed:** "the encryption keys were changed, which is quite predictable. Also the RSA keys which are used for signing the parts of a tree with the controllers' IPs and update URLs and the corresponding public RSA keys within the bots were also changed." ^f2
- **Possibly two controlling groups:** "two different RSA keys are used within a tree which makes us think that probably two different groups are in possession of each key and are currently controlling the botnet." ^f3

## Views

- "It is impossible to neutralize a botnet by taking control over the controller machines or substituting the controller list without any additional actions. The botnet master might know the list of active router IPs, can connect to them directly and push the bot update again along with the new controllers list." ^v1
- "We believe that the most effective method to disable a botnet is finding the people who are behind it." ^v2
