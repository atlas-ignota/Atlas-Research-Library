---
type: source
kind: post
title: "Tracking Malicious Glupteba Activity Through the Blockchain"
author: ["Nozomi Networks Labs"]
issued: 2022-12-15
publisher: "Nozomi Networks"
link: "https://www.nozominetworks.com/blog/tracking-malicious-glupteba-activity-through-the-blockchain"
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

# Tracking Malicious Glupteba Activity Through the Blockchain

**Provenance.** Nozomi Networks' analysis of Glupteba's Bitcoin-based command channel a year after Google's takedown. Found by web search. Read in full (downloaded with `fetch-source`).

**Who is behind it.** Nozomi Networks Labs, an OT/IoT security vendor's research team, independent of Google. Its sample counts come from public malware repositories.

## Facts

- **Why it resists takedown:** "Once a transaction has been validated, there is no way to erase it – this is the nature of the blockchain. Using this mechanism to distribute C2 domain means that law enforcement officers, network defenders, and incident responders have no way to take down the Bitcoin address and erase the transaction." Without the wallet's private key, "taking over the botnet is not possible". ^f1
- **Campaign history:** "We have been able to identify 15 Glupteba bitcoin addresses spawning over 4 years and what we believe to be 4 different campaigns." ^f2
- **Rebuilt, larger:** "The latest and ongoing campaign started in June 2022, 6 months after the Google lawsuit, and this time the number of malicious bitcoin addresses significantly increased." "there was a tenfold increase in TOR hidden service being used as C2 servers since the 2021 campaign." ^f3

## Views

- "we have seen how the actions Google took to disrupt the Glupteba botnet had an impact on the 2021 campaign, which we believe ended abruptly. Even with Google winning a favorable ruling recently, we hoped it would have inflicted a severe blow to Glupteba operations, but almost a year later we can say it most likely did not. Indeed, it took Glupteba about six months to build a new campaign from scratch and distribute it in the wild, and this time on a much larger scale." ^v1
- Nozomi notes the same public ledger lets defenders hunt for the botnet's transactions, but this does not remove the channel. ^v2

## Recovery-clock qualification — codex-1, 2026-10-12

**Provenance of addition.** A parallel reader reread the report; I checked its malware-sample methods, transaction chronology and campaign tables on the primary webpage.

- The analysis used "over 1500 Glupteba samples" plus blockchain scanning, passive DNS and certificate transparency (method paragraph). Original analysis, published December 2022. ^f4
- Campaign 3's table records an active wallet through "2021-12-29 10:15"; the chronology also records new pointer transactions on December 7 and 9 (Campaign 3 table; transaction chronology). Original ledger analysis, 2021 events. It is not a measure of successful control over infected devices. ^f5

**Library interpretation.** The six-month interval in ^f3 is the appearance of a new campaign, not six verified months without functioning C2. [[Google Killed a Criminal Botnet - Did a Bitcoin Transaction Resurrect It]] independently reported same-day redirection attempts. Tenfold growth in Tor services does not establish tenfold growth in infections. The November 2022 court ruling also occurred after the June campaign appeared, so it should not be folded into the December-to-June interval.
