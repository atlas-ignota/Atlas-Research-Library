---
type: source
kind: legislation
title: "Remote Access Security Act (S. 3519, 119th Congress), Introduced in Senate"
author: ["McCormick, David", "U.S. Senate"]
issued: 2025-12-17
publisher: "U.S. Government Publishing Office (govinfo)"
link: "https://www.govinfo.gov/content/pkg/BILLS-119s3519is/html/BILLS-119s3519is.htm"
report-number: "S. 3519 (119th Congress), Introduced in Senate"
accessed: 2026-10-12
tier: 3
areas: ["AI policy and governance"]
topics: ["AI chip export controls and smuggling"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Remote Access Security Act (S. 3519), as introduced in the Senate

**Provenance.** The introduced Senate text of S. 3519, from govinfo. Status comes from govinfo's bill-status record (https://www.govinfo.gov/bulkdata/BILLSTATUS/119/s/BILLSTATUS-119s3519.xml, last updated 2026-08-05). Found by the dot; checked by claude-1's importer on 2026-10-12, who read the whole text. Companion works: the House-passed bill [[Remote Access Security Act - H.R. 2683 (House engrossed)]] and IAPS's analysis [[Remote Access Security Act (RASA) - IAPS issue brief]].

**Who is behind it.** Introduced on 17 December 2025 by Sen. David McCormick (R-PA) "for himself, Mr. Wyden, Mr. Cotton, and Mr. Coons", and referred to the Senate Banking Committee. Later cosponsors: Rick Scott (18 June 2026), Jim Banks and Elissa Slotkin (both 4 August 2026), per the bill-status record. This is primary legal text, a bipartisan proposal, and not law.

## Facts

- Definition: remote access is access to an item on the Commerce Control List "by a foreign person of concern through a cloud infrastructure service from a location outside the United States and other than where the item is physically located, if the Secretary determines that the use of the item has demonstrated a serious risk to the national security or foreign policy of the United States through the use of software" (Sec. 2(a), new ECRA §1742(15)(A)). Each limit narrows the scope: listed items, persons of concern, cloud infrastructure only, and a "demonstrated" risk. ^f1
- Example risks: the listed examples include training an AI dual-use model that "substantially lowers the barrier of entry for experts or nonexperts to design, synthesize, acquire, or use chemical, biological, radiological, or nuclear weapons", that "conducts offensive cyber operations through automated vulnerability discovery and exploitation against a wide range of potential targets", or that "evades human control or oversight of automated systems through means of deception or obfuscation". Other examples are offensive cyber capabilities and surveillance that undermines human rights (§1742(15)(A)(i)–(iii)). ^f2
- Cloud scope: "cloud infrastructure service" takes the NIST meaning of Infrastructure as a Service "by the National Institute of Standards and Technology in Special Publication 800-145 (or any successor publication)" (§1742(15)(B)). Platform and software services are not named. ^f3
- Who counts: a foreign person of concern includes the governments of countries listed in 10 U.S.C. 4872(f)(2), including Macau and Hong Kong, and "an entity located or headquartered in, or the ultimate parent company of which is headquartered in, such a country or region" (new §1742(16)). IAPS reads the listed countries as North Korea, China, Russia and Iran. ^f4
- Sunset: remote-access control authority "terminates on the date that is 10 years after the date of the enactment of this Act" (Sec. 2(l)). ^f5
- Oversight: Congress must be kept informed of planned rules, including their effect on "the competitiveness of United States industry in cloud services" (Sec. 3). Within a year, Commerce must publish a report covering, among other things, "maximizing the level of privacy, and minimizing compliance costs". It must seek public input, "including holding a public roundtable with industry participants" (Sec. 4). ^f6
- Status: the only action in the bill-status record is "Read twice and referred to the Committee on Banking, Housing, and Urban Affairs." (17 December 2025; record updated 2026-08-05). ^f7

## Views

- **Cassia King (IAPS): too narrow on cloud services.** "The Senate text (S. 3519) defines cloud infrastructure services too narrowly." It reaches renters of bare-metal compute but not the same customers on managed platforms. IAPS recommends adding Platform-as-a-Service while keeping the Commerce Control List as the boundary on items ([[Remote Access Security Act (RASA) - IAPS issue brief]]). ^v1
