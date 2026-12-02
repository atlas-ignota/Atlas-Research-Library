---
type: source
kind: post
title: "Who killed Mozi? Finally putting the IoT zombie botnet in its grave"
author: ["Čermák, Miloš", "Bešina, Ivan", "Škuta, Michal", "ESET Research"]
issued: 2023-11-01
publisher: "ESET WeLiveSecurity"
link: "https://www.welivesecurity.com/en/eset-research/who-killed-mozi-finally-putting-the-iot-zombie-botnet-in-its-grave/"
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

# Who killed Mozi - Finally putting the IoT zombie botnet in its grave

**Provenance.** ESET's research post on the 2023 shutdown of the Mozi peer-to-peer IoT botnet. Found by web search. Read in full (downloaded with `fetch-source`).

**Who is behind it.** ESET malware researchers. It is vendor research, and its attribution of who did the shutdown is a hypothesis.

## Facts

- **Sudden collapse:** "In August 2023, the notorious Mozi botnet, infamous for exploiting vulnerabilities in hundreds of thousands of IoT devices each year, experienced a sudden and unanticipated nosedive in activity. First observed in India on August 8th, 2023 and a week later in China on August 16th". ^f1
- **Delivered through the P2P network itself:** ESET found "a kill switch on September 27th, 2023", a control payload "inside a user datagram protocol (UDP) message that was missing the typical encapsulation of BitTorrent's distributed sloppy hash table (BT-DHT) protocol". "The person behind the takedown sent the control payload eight times, each time instructing the bot to download and install an update of itself via HTTP." ^f2
- **What the replacement did:** it killed the original Mozi process, disabled services such as SSH, replaced the Mozi file with itself, and blocked ports with "iptables -j DROP". ^f3
- **Signed with the real key:** "Our analysis of the kill switch shows a strong connection between the botnet's original source code and recently used binaries, and also the use of the correct private keys to sign the control payload." ^f4
- **The bots were neutralised, not removed:** "Despite the drastic reduction in functionality, Mozi bots have maintained persistence, indicating a deliberate and calculated takedown." ^f5

## Views

- ESET hypothesises "two potential originators of this takedown: the Mozi botnet creators, or Chinese law enforcement forcing the cooperation of the creators". It notes that the targeting of India and then China a week later "suggests that the takedown was carried out deliberately". This is inference from timing and the use of the signing key; no one has claimed the action. ^v1
