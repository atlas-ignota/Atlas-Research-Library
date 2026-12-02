---
type: source
kind: testimony
title: "Written Testimony of Richard Domingues Boscovich, Assistant General Counsel, Digital Crimes Unit, Microsoft Corporation, Before the Senate Committee on the Judiciary Subcommittee on Crime and Terrorism: Taking Down Botnets: Public and Private Efforts to Disrupt and Dismantle Cybercriminal Networks"
author: ["Boscovich, Richard Domingues", "Microsoft"]
issued: 2014-07-15
publisher: "U.S. Senate Committee on the Judiciary"
link: "https://www.judiciary.senate.gov/imo/media/doc/07-15-14BoscovichTestimony.pdf"
accessed: 2026-10-12
tier: 3
areas: ["AI infrastructure security"]
topics: ["Botnet and malware takedowns","Takedown and sinkhole infrastructure custodians","Legal authorities to take down a rogue AI deployment","Sinkhole custody, renewal and residual infections"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Written Testimony of Richard Domingues Boscovich - Taking Down Botnets (2014)

**Provenance.** Microsoft's written testimony to the Senate Judiciary Subcommittee on Crime and Terrorism hearing of 15 July 2014. Found by web search. A sub-agent downloaded the PDF with `fetch-source`; I read it in full. Page numbers are printed pages.

**Who is behind it.** Richard Boscovich, a former federal prosecutor and then Assistant General Counsel of Microsoft's Digital Crimes Unit. Advocacy for Microsoft's civil-litigation model and for law changes.

## Facts

- **Civil, not criminal:** "Microsoft's anti-botnet program uses the civil litigation system." "While Microsoft clearly does not have access to criminal enforcement tools, we work to partner with law enforcement wherever appropriate" (p. 2). ^f1
- **The basic move:** "Microsoft asks a court for permission to sever the command-and-control structures of the most destructive botnets, breaking communication lines to either the domains or Internet protocol (IP) addresses that cybercriminals use to control the botnet." Traffic is then "routed to domains controlled by Microsoft" (p. 6). ^f2
- **What a court granted (Citadel, 2013):** an "emergency temporary restraining order, seizure order, and an order to show cause for preliminary injunction" under the CFAA, CAN-SPAM, ECPA, the Lanham Act, RICO and state law (p. 6). The order made registries redirect live domains and transfer unregistered ones, made ISPs log traffic, and authorised Microsoft to redirect infected computers "and install a curative file that stops the harmful acts of the botnet" (pp. 6–7). ^f3
- **Scale and a first:** the order covered "more than 1,400 Citadel botnets", and was "the first time that law enforcement and the private sector worked together in this way to execute a civil seizure warrant as part of a botnet disruption operation" (p. 7). ^f4
- **Peer-to-peer was harder:** GameOver Zeus "stole passwords via peer-to-peer technology, making it particularly difficult to track". Microsoft supplied analysis and a cleaning tool while the FBI and DOJ took the domains (p. 4). ^f5
- **Cleanup pipeline:** Microsoft's threat-intelligence programme gives ISPs and CERTs updated infection data "approximately every 30 seconds"; "As of 2013, 44 organizations in 38 countries" received it (p. 7). ^f6
- **Team size:** the Digital Crimes Unit is "a team of more than 100 technical, legal and business experts" (p. 5). ^f7

## Views

- "Microsoft's philosophy to fighting botnets is simple: we aim for their wallets" (p. 4). The goal is to raise criminals' costs to the point that "they are discouraged from establishing new botnets" (p. 5). ^v1
- Boscovich supports amending the CFAA to cover "trafficking in access to botnets" and to drop the intent-to-defraud requirement in section 1030(a)(6) (p. 8). ^v2
- "The criminals will continue to evolve and develop more sophisticated tools. So will Microsoft" (p. 9). ^v3
