---
type: source
kind: post
title: "Disrupting the Glupteba operation"
author: ["Huntley, Shane", "Nagy, Luca", "Google Threat Analysis Group"]
issued: 2021-12-07
publisher: "Google Threat Analysis Group"
link: "https://blog.google/threat-analysis-group/disrupting-glupteba-operation/"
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

# Disrupting the Glupteba operation

**Provenance.** Google TAG's technical post accompanying Google's December 2021 lawsuit against the Glupteba botnet operators. Found by web search. Read the body (downloaded with `fetch-source`). The companion legal post ("New action to combat cyber crime") and Google's November 2022 post on the court ruling were not read directly.

**Who is behind it.** Shane Huntley and Luca Nagy of Google's Threat Analysis Group. A company account of its own action.

## Facts

- **Backup control on the blockchain:** "the operators of Glupteba are likely to attempt to regain control of the botnet using a backup command and control mechanism that uses data encoded on the Bitcoin blockchain." "In the event that the main C2 servers do not respond, the infected systems can retrieve backup domains encrypted in the latest transaction from the following bitcoin wallet addresses". ^f1
- **Encryption:** "The blockchain transaction's OP_RETURN data can be decrypted using AES-256 GCM to provide a backup command and control domain name." ^f2
- **Google's own-platform actions:** "We've terminated around 63M Google Docs observed to have distributed Glupteba, 1,183 Google Accounts, 908 Cloud Projects, and 870 Google Ads accounts associated with their distribution." "3.5M users were warned before downloading a malicious file". ^f3
- **Partners:** "our team partnered with Internet infrastructure providers and hosting providers, including Cloudflare, to disrupt Glupteba's operation by taking down servers and placing warning interstitial pages in front of the malicious domain names." ^f4
- **Distribution:** "primarily distributed through pay per install (PPI) networks and via traffic purchased from traffic distribution systems (TDS)". ^f5

## Views

- "We believe this action will have a significant impact on Glupteba's operations. However, the operators ... are likely to attempt to regain control". ^v1
