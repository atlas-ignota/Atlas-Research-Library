---
type: source
kind: paper
title: "Inside the Slammer worm"
author: ["Moore, D.", "Paxson, V.", "Savage, S.", "Shannon, C.", "Staniford, S.", "Weaver, N."]
issued: 2003-07
publisher: "IEEE Security & Privacy"
link: "http://dx.doi.org/10.1109/MSECP.2003.1219056"
doi: "10.1109/msecp.2003.1219056"
accessed: 2026-10-12
license: "IEEE copyright; author copy at https://cseweb.ucsd.edu/~savage/papers/IEEESP03.pdf"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Botnet and malware takedowns"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Inside the Slammer Worm

**Provenance.**
- **What it is.** The standard measurement paper on the January 2003 SQL Slammer worm, in IEEE Security & Privacy (July/August 2003, pp. 33–39).
- **Copy read.** Stefan Savage's author copy, downloaded with `fetch-source`. The 8.5-second doubling figure comes from the companion CAIDA page "The Spread of the Sapphire/Slammer Worm" (`caida.org/catalog/papers/2003_sapphire/`), also downloaded.
- **How found and read.** Found by a sub-agent searching for worm-response speed. I checked the quotes against both texts. Page numbers are the journal's.

**Who is behind it.** Researchers at CAIDA/UC San Diego, ICSI/LBNL and Silicon Defense, including leading internet-measurement and worm researchers (Paxson, Savage, Weaver, Staniford). Academic measurement.

## Facts

- **Speed:** "the worm infected more than 90 percent of vulnerable hosts within 10 minutes" (p. 33). "In approximately three minutes, the worm achieved its full scanning rate (more than 55 million scans per second)" (p. 33). The CAIDA companion page says that "in the first minute, the infected population doubled in size every 8.5 (±1) seconds". Code Red, two years earlier, "had a leisurely 37 minutes of population doubling time" (p. 33). ^f1
- **Scale and patch status:** Slammer infected "at least 75,000 hosts, perhaps considerably more". Microsoft had "released a patch for the vulnerability before the vulnerability was publicly disclosed" (p. 33), six months earlier. ^f2
- **Mechanism:** "a single 404-byte user diagram [sic] protocol (UDP) packet" (p. 34). ^f3
- **Containment:** "Within an hour, many sites began filtering all UDP packets with a destination port of 1434". But "it did nothing to limit the worm's spread. The earliest filtering began long after Slammer had infected almost all susceptible hosts" (p. 37). ^f4
- **Filtering was easy only by luck:** had the worm used a common service port, filtering "could have caused significant disruption to legitimate traffic" (p. 37). ^f5
- **No attribution:** "no one has discovered patient 0, the initial point of infection" (sidebar, p. 38). ^f6

## Views

- The authors: "there is no conceivable way for system administrators to respond to threats of this speed"; "Human-mediated filtering provides no benefit for actually limiting the number of infected machines" (pp. 38–39). ^v1
- "It is sobering that worms such as Slammer preclude human-time response and, to date, deter attribution and prosecution" (p. 39). They call for tools "that automatically detect and respond to worms" (p. 39). ^v2

## Summary

Slammer exploited a patched-but-unpatched SQL Server flaw with a single UDP packet. Because it needed no handshake, its spread was limited only by network bandwidth. It doubled every 8.5 seconds and saturated its vulnerable population within ten minutes, causing outages in banking, emergency dispatch and airline systems. Operators reacted within an hour by filtering the worm's port, which was fast by human standards but irrelevant to the spread. It merely reduced the flood of traffic. Filtering worked at all only because port 1434 carried almost no legitimate traffic. Nobody found the origin or author. The authors conclude that against fast self-propagating code, human-in-the-loop response cannot affect infection counts, so defences must be automatic.

## Key numbers

- Doubling time: 8.5 ± 1 seconds (CAIDA page; ^f1). Code Red: 37 minutes (p. 33).
- Time to infect 90% of vulnerable hosts: 10 minutes (p. 33; ^f1).
- Peak scan rate: more than 55 million per second, reached in about 3 minutes (p. 33).
- Infected hosts: at least 75,000 (p. 33; ^f2).
- First large-scale filtering: within an hour (p. 37; ^f4).

## Methods and limits

- Measured with network telescopes (monitored unused address space), which estimate infections and scan rates but see only part of the internet.
- Slammer had no payload and no control channel; it is a pure spreading case, not a botnet.
