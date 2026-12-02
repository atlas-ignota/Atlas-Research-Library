---
type: source
kind: post
title: "Inside the Takedown of ZOMBIE SPIDER and the Kelihos Botnet"
author: ["CrowdStrike Falcon Intelligence"]
issued: 2017-04-13
publisher: "CrowdStrike"
link: "https://www.crowdstrike.com/en-us/blog/inside-the-takedown-of-zombie-spider-and-the-kelihos-botnet/"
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

# Inside the Takedown of ZOMBIE SPIDER and the Kelihos Botnet

**Provenance.** CrowdStrike's account of the April 2017 Kelihos takedown and the arrest of its operator. Found by web search. Read in full (downloaded with `fetch-source`).

**Who is behind it.** CrowdStrike's intelligence team, which helped the FBI seize the botnet. A vendor account that ends with a product pitch, which this note leaves out.

## Facts

- **One operator, many botnets:** Pyotr Levashov "was the primary threat actor behind Kelihos, and its predecessors Waledac and Storm". He had for "several years" been "the subject of an international law enforcement operation led by the FBI". ^f1
- **Each takedown made it stronger:** "Kelihos is a multi-purpose P2P botnet that emerged in late 2010, shortly after its predecessor (known as Waledac) was dismantled." "Since its inception, Kelihos has been subject to several takedown operations and each time the botnet has been rebuilt in a new, more robust manner." ^f2
- **Built to resist analysis:** "its network protocol contains several layers of encryption including RSA, blowfish, and a custom obfuscation algorithm". The fifth generation dated from summer 2013, at "50,000 to 75,000 infected machines". ^f3
- **Order of operations:** "Arresting Levashov was a critical first step in dismantling his incalculably destructive global enterprise – the next step was neutralizing the Kelihos botnet itself." ^f4
- **Mechanism, peer-list poisoning:** "The process involved propagating a carefully crafted peer list that prevented the threat actor ... from communicating with infected systems. As a result of the peer list poisoning, the P2P network was transformed into a centralized network, with infected systems only allowed to communicate with a sinkhole established by law enforcement." 50,541 unique infections then contacted the sinkhole. ^f5

## Views

- CrowdStrike: "we have not seen the last of this breed of criminal enterprises." ^v1
