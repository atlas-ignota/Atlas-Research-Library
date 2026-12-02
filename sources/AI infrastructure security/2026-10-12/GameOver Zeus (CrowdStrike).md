---
type: source
kind: post
title: "GameOver Zeus"
author: ["Meyers, Adam", "CrowdStrike"]
issued: 2014-06-04
publisher: "CrowdStrike"
link: "https://www.crowdstrike.com/en-us/blog/gameover/"
accessed: 2026-10-12
tier: 3
areas: ["AI infrastructure security"]
topics: ["Botnet and malware takedowns","Durability and rebound after botnet takedowns"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# GameOver Zeus (CrowdStrike)

**Provenance.** CrowdStrike's blog post on the technical side of Operation Tovar, by Adam Meyers, head of its intelligence team. Found by web search. Read in full (downloaded with `fetch-source`).

**Who is behind it.** CrowdStrike was one of the two lead technical partners named by the DOJ. It is a vendor describing its own work, so some marketing tone is to be expected.

## Facts

- **Preparation:** the 30 May 2014 disruption "was the culmination of months of activities, including technical analysis, legal documentation, and a tremendous amount of investigation". CrowdStrike "provided technical expertise to permit the enforcement of a Temporary Restraining Order (TRO)". ^f1
- **Layered architecture:** the bot uses "a proprietary Peer-to-Peer (P2P) communication protocol", and "Some parts of the protocol use digital signatures to prevent unauthorized data from being distributed across the P2P layer." "If the P2P cannot be contacted using known peers, a Domain Generating Algorithm (DGA) is the fallback channel", generating "1,000 domains per week". ^f2
- **Three steps, done together:** "the DGA had to be mitigated, the P2P channel needed to be disrupted, and lastly the backend needed to be taken offline." ^f3
- **How:**
  - DGA: "The DGA mitigation was accomplished by reverse engineering the algorithm used for domain generation", producing lists of domains that were sinkholed.
  - P2P: "The P2P layer was disrupted by propagating a peer list that would prevent the adversary from introducing new peers, and would propagate throughout the P2P network."
  - Backend: this "needed to be coordinated with the disruption of the botmaster's backend systems, which would prevent them from being able to take action in the first few hours".
  ^f4
- **Scale:** "the successful quarantining of more than 2,000,000 infected machines", which "should therefore be regarded as a lower bound". This differs from the DOJ's estimate of 0.5–1 million, probably because the two counted differently. ^f5

## Views

- The effort was "extremely well coordinated; this was a necessity to prevent the adversary from reacquiring control over the botnet." ^v1
