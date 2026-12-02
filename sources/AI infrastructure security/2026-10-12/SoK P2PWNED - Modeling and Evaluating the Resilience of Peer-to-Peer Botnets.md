---
type: source
kind: paper
title: "SoK: P2PWNED - Modeling and Evaluating the Resilience of Peer-to-Peer Botnets"
author: ["Rossow, Christian", "Andriesse, Dennis", "Werner, Tillmann", "Stone-Gross, Brett", "Plohmann, Daniel", "Dietrich, Christian J.", "Bos, Herbert"]
issued: 2013-05
publisher: "2013 IEEE Symposium on Security and Privacy"
link: "http://dx.doi.org/10.1109/SP.2013.17"
doi: "10.1109/sp.2013.17"
accessed: 2026-10-12
license: "IEEE copyright; authors' copy at https://christian-rossow.de/publications/p2pwned-ieee2013.pdf"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Botnet and malware takedowns","Durability and rebound after botnet takedowns"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# SoK P2PWNED - Modeling and Evaluating the Resilience of Peer-to-Peer Botnets

**Provenance.** An IEEE S&P 2013 systematisation-of-knowledge paper, read from the first author's website (downloaded with `fetch-source`). Found by web search; it is also reference [18] in [[Beheading Hydras - Performing Effective Botnet Takedowns]]. A sub-agent read it in full and I checked the quotes against the extraction. Locations are by section; the extraction has no printed page numbers. Ligatures are normalised. No full text is made: the paper is IEEE copyright, and the authors' free copy is linked above.

**Who is behind it.**
- **Authors and affiliations.** Institute for Internet Security Gelsenkirchen, VU Amsterdam, Fraunhofer FKIE, Dell SecureWorks (Stone-Gross) and CrowdStrike (Werner).
- **Funding.** The German Federal Ministry of Education and Research, an ERC Starting Grant and EU FP7 SysSec. Acknowledgements thank the Shadowserver Foundation.
- **Takedown experience.** Several authors ran takedowns they describe ("first-hand takedown experience"). Werner's Kaspersky and CrowdStrike reports are the sources for the Kelihos and Miner facts, so on those points the authors are partly reporting their own operations.
- **Withheld details.** Some were left out deliberately "such that they cannot be directly applied by botmasters to harden their botnets" (§VII).

## Facts

- **Why P2P matters:** "Many P2P botnets are far more resilient to takedown attempts than centralized botnets, because they have no single points of failure" (Abstract). Taking out central components "usually has a minimal effect, as the P2P layer can easily be used to redirect bots to alternative servers" (§II.A). ^f1
- **Size and lifetime:** "some P2P botnet families contain over a million bots" (Abstract). "the minimum botnet family lifetime encountered so far is eight months (Miner), while Sality has been active five years" (§II.A). Sensors counted "more than a million infections per day (unique IP addresses) for ZeroAccess and Sality" (§V.B). ^f2
- **Kelihos fell twice and returned:** "Researchers successfully sinkholed the first two variants of Kelihos using peer list manipulation attacks. The two sinkholing attacks took place in September 2011 and March 2012, respectively" (§II.B.5, repeating co-author Werner's reports). A third variant was active in November 2012 (Table III). "Kelihos is relatively easy to sinkhole, but requires intensive tracking by researchers due to its frequent encryption and protocol changes" (§VI.B). ^f3
- **Signed commands block takeover:** "all active botnets secure their command layers with RSA signatures. This does provide real security by preventing third parties from injecting unauthorized new commands" (§VI.A). Defenders can cut bots off but cannot order them to stop. ^f4
- **Some designs resist sinkholing:**
  - Sality: "we conclude that Sality's design is extremely resilient to sinkholing" (§VI.B.2). Its peer-reputation scheme keeps trusted entries.
  - P2P Zeus (GameOver Zeus, though the paper does not use that name): "This P2P variant of Zeus appears to be designed to withstand the attacks routinely executed against traditional Zeus botnets" (§II.B.8). It falls back to "randomly contacting one of 1,000 weekly generated domains", so "As long as these secondary channels remain intact, sinkholing operations against Zeus are only temporarily successful" (§VI.B.4).
  ^f5
- **Networks heal:** "We found routable peers to recover quickly in the botnets we studied" (§VI.C). This was tested on single nodes only. ^f6
- **But none is invulnerable:** "all real-world P2P botnets are susceptible to at least one of the mitigation strategies we model" (§VII). ^f7

## Views

- **Prefer sinkholing to partitioning.** "We believe that sinkholing is generally the preferred attack, and that partitioning attacks should be seen as a last resort" (§VI.C). Partitioning cannot be undone, while sinkhole logs can be used "to coordinate cleanups to ultimately eliminate infections" (§VI.C). ^v1
- **Sustained cost.** "attacking networks containing millions of peers requires significant resources which may need to remain available over the long term" (§VII). A P2P sinkhole must keep speaking the protocol and keep flooding announcements, or the bots drift back. ^v2
- **Legal limits are unsettled.** "there is a pressing need for debate to establish clear boundaries on how far authorities are allowed to go when disabling P2P botnets" (§VII). ^v3
- **Alternatives to technical attack (§VII):**
  - Remote disinfection is "currently considered unethical because it could cause collateral damage".
  - Law enforcement might "capture infrastructure used by the botmaster to create commands, in which case infected hosts could be commanded to clean up".
  - Polluting stolen data could "render the botnet unprofitable for the botmaster".
  - The paper concludes that "research on alternative P2P botnet mitigation methods is urgently needed" (§IX).
  ^v4

## Summary

The paper models peer-to-peer botnets as graphs and sorts the ways to attack them into two kinds:
- **Intelligence:** crawling the network, or planting sensor nodes that bots contact.
- **Disruption:** partitioning the network into isolated pieces, sinkholing (poisoning peer lists so bots talk only to defenders), or poisoning the command layer.

The authors reverse-engineered the main P2P families of 2006–2012 and measured the eleven botnet instances (four families) live in November 2012. Sensors find far more bots than crawlers, more than a million IPs a day for each of Sality and ZeroAccess, because most bots sit behind NAT and cannot be crawled. Sinkholing prototypes tested in the wild worked against Kelihos and ZeroAccess. They failed against Sality, whose reputation system protects trusted peers, and against P2P Zeus, which blacklists aggressive peers and falls back to hard-coded IPs and then a weekly DGA. Every botnet signed its commands, so defenders could never simply instruct the bots to stop. The authors conclude that each takedown is bespoke, must be sustained, and is often temporary. Durable options lie outside the protocol: seizing the operator's signing keys, attacking revenue, and settling the legal limits of intervention.

## Key numbers

- Live P2P botnets measured in November 2012: eleven instances across four families (Sality v3/v4, ZeroAccess v1/v2, P2P Zeus, Kelihos v3) (Table III).
- Sensor counts per day (Table III): Sality v3 912,090; ZeroAccess v2 between 227,328 and 443,039 per network; P2P Zeus 193,495. Crawling undercounts Sality by a factor of more than 100 (§V.B).
- P2P Zeus adds up to 25,000 new infections a day (§V.D). Its DGA fallback activates after 7 days without updates and uses 1,000 domains a week (§VI.B.4).
- Family lifetimes: from eight months (Miner) to five years (Sality, active since early 2008) (§II.A).

## Methods and limits

- Counts are 24-hour snapshots by IP address and are distorted by IP churn. Sensors were used only in UDP-based botnets.
- The sinkholes were prototypes, not full takedowns. Partitioning was tested on single nodes only.
- Some details are withheld, and authors helped run several of the takedowns they cite.
