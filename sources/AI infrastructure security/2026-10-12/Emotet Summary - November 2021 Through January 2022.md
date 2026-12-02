---
type: source
kind: post
title: "Emotet Summary: November 2021 Through January 2022"
author: ["Duncan, Brad", "Palo Alto Networks Unit 42"]
issued: 2022-05-17
publisher: "Palo Alto Networks Unit 42"
link: "https://unit42.paloaltonetworks.com/emotet-malware-summary-epoch-4-5/"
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

# Emotet Summary - November 2021 Through January 2022

**Provenance.** A Unit 42 threat-research summary of Emotet's return after the January 2021 takedown. Found by web search. I read the timeline sections (downloaded with `fetch-source`).

**Who is behind it.** Brad Duncan of Palo Alto Networks' Unit 42, a long-time malware-traffic analyst. Vendor threat intelligence, generally factual; it cites outside researchers for the first sightings.

## Facts

- **The return:** "Although a coordinated law enforcement effort shut down this malware in January 2021, Emotet resumed operations in November 2021." ^f1
- **How it came back:** "On Sunday, Nov. 14, 2021, security researcher Luca Ebach discovered a new Emotet binary delivered through a Trickbot infection. By Monday, Nov. 15, the Emotet infrastructure had resumed normal operations and began generating a large volume of malicious spam." This repeats Ebach's finding. ^f2
- **New infrastructure:** "The new Emotet infrastructure is running on two separate botnets designated as epoch 4 and epoch 5." The new loader "is similar to Emotet DLLs before the January 2021 takedown". ^f3
- **Back in business within weeks:** "By Dec. 7, the Cryptolaemus research team confirmed Cobalt Strike had been deployed to Emotet-infected Windows hosts." ^f4
- **Back to top rank:** "Since its return in November 2021, Emotet has once again become one of the most prolific malware families in our current threat landscape." ^f5

## Views

- None beyond the assessment in ^f5. ^v1
