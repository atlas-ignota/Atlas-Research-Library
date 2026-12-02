---
type: source
kind: report
title: "The evolving threat landscape. How encryption, proxies and AI are expanding cybercrime. Internet Organised Crime Threat Assessment (IOCTA) 2026"
author: ["Europol"]
issued: 2026
publisher: "Publications Office of the European Union"
link: "https://www.europol.europa.eu/cms/sites/default/files/documents/IOCTA-2026.pdf"
doi: "10.2813/5737847"
accessed: 2026-10-12
license: "Reproduction is authorised provided the source is acknowledged (photos and third-party material excepted)"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Botnet and malware takedowns", "Takedown and sinkhole infrastructure custodians"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# IOCTA 2026 - Internet Organised Crime Threat Assessment

**Provenance.** Europol's annual strategic threat assessment for EU cybercrime, covering 2025 activity. Found by web search for 2026 takedown and rogue-AI material; read from the Europol PDF, downloaded with `fetch-source`. I read the key findings, chapter 1 (enablers), the Endgame and Eastwood boxes in chapter 3, and "Looking ahead". Page numbers are the printed ones. `bib` gives the year only; the Europol news page did not load, so no month is recorded.

**Who is behind it.** Europol's European Cybercrime Centre (EC3). Per the methodology appendix, it rests on "criminal intelligence stemming from operational activities supported by Europol's European Cybercrime Centre (EC3)" in 2025, plus other sources. It is a law-enforcement view. The agency coordinates many of the operations it describes, so it tends to report its own operations as successes. It gives few measured outcomes and no costs.

## Facts

- **Endgame, May 2025:** the action against initial-access malware "dismantled Bumblebee, Lactrodectus, Qakbot, Hijackloader, DanaBot, Trickbot and Warmcookie malware strains". "Around 300 servers were taken down worldwide, 650 domains neutralised, and international arrest warrants issued against 20 targets" (p. 28). Europol's own operation, summarised from its 2025 press release. ^f1
- **Endgame, November 2025:** against Rhadamanthys, VenomRAT and Elysium, "More than 1 000 servers worldwide were taken down or disrupted and the main suspect behind VenomRAT arrested in Greece" (p. 28). ^f2
- **Private-sector dependence:** "The success of LEAs actions against key enablers also relies on contributions from the private sector, providing technical support to the takedown, as well as infrastructure identification and mapping" (p. 28). ^f3
- **Rebound after Operation Eastwood (July 2025, 19 countries, against the pro-Russian DDoS network NoName057(16)):** "a decline in activity of the NoName057(16) was initially seen, however capability was quickly recovered and their activity resumed" (p. 29). No timescale given. ^f4
- **Market displacement:** "Following takedowns, users migrate to other marketplaces, moving where the number of listings rapidly increases." After Archetyp Market was taken down in June 2025, a new market, BlackOps, "immediately listed 41 942 items" in July 2025 (p. 12). ^f5
- **Forum regrowth:** "When forums collapse, user migration is rapid, and new iterations or successor forums emerge within weeks, sometimes backed by the same core actors" (p. 13). ^f6
- **Hosting that ignores takedown requests:** bulletproof hosting providers are "nested across several jurisdictions, systematically disregarding abuse notifications and judicial takedown requests" (p. 13). Some groups run their own hardware: "By owning the hardware, these groups effectively avoid localisation and seizure warrants" (p. 13). ^f7
- **Re-infection of proxies:** for residential proxy networks, "even following a disruption causing a proxy's unavailability, the vulnerability leveraged for the initial compromise is likely still present and may be exploited again, by a different actor" (p. 13). ^f8
- **Speed gap at the domain layer:** "The absence of automated reporting interfaces and the reliance on slow, cross-border judicial assistance protocols prevent the mitigation (e.g. blocking or take-down of malicious domains) required to stop automated fraud and malware distribution campaigns before they reach scale" (p. 14). ^f9
- **Agentic AI in crime:** on fraud, agentic AI "remains a developing driver for crime" (p. 21). The forward-looking section says "Cybercrime actors have already begun leveraging agentic AI systems capable of autonomously conducting entire criminal workflows with little to no human involvement" (p. 36). The report gives no case for the second claim. ^f10

## Views

- Europol expects agentic AI to let offenders "distance themselves from illicit operations, transforming cybercrime into an increasingly intangible and evasive threat" (p. 36). This is a forecast and no evidence is given. ^v1
- Europol says fraud networks that can buy SIM cards in bulk "will be able to regenerate their infrastructure indefinitely" as long as bulk purchase and registration remain possible. It recommends anti-spoofing measures and stronger identity checks in telecoms (p. 37). The argument is that takedowns cannot outpace regeneration while the input resource stays cheap and unverified. ^v2
- Europol says law enforcement's future capacity "will depend on its capacity to harness innovative technologies, to be able to lawfully access critical data, and to collaborate more closely with the private sector" (p. 36). ^v3

## Summary

IOCTA 2026 is Europol's account of the 2025 cybercrime landscape. On takedowns, its message is mixed. Coordinated operations still remove infrastructure at scale: Endgame's 2025 phases took down hundreds to more than a thousand servers and hundreds of domains. Europol says these operations depend on private firms to map and identify infrastructure. But the report also says repeatedly that the ecosystem regrows. Users leave a closed market for successors that list tens of thousands of items within weeks. Forums re-form "within weeks". NoName057(16) recovered "quickly" after Operation Eastwood. Residential proxy networks are re-infected through the same unpatched flaws. Europol names the structural reasons: bulletproof hosting that ignores takedown requests, self-owned hardware out of reach of seizure warrants, cross-border judicial assistance too slow for automated campaigns, and cheap inputs (SIM cards, domains) that let networks rebuild "indefinitely". On AI, the report says agentic AI is starting to run whole criminal workflows, but gives no documented case.

## Key numbers

- Endgame, May 2025: about 300 servers, 650 domains, 20 arrest warrants (p. 28; ^f1).
- Endgame, November 2025: more than 1,000 servers (p. 28; ^f2).
- Operation Eastwood: 19 countries (p. 29).
- BlackOps listed 41,942 items on launch and 63,979 by the end of November 2025 (p. 12).

## Methods and limits

- Law-enforcement intelligence from EC3-supported investigations; no stated method for the outcome claims. Rebounds are stated qualitatively ("quickly", "within weeks"), without dates or measurements.
- Operation counts come from Europol's own press releases, so they report actions taken, not lasting effect.
