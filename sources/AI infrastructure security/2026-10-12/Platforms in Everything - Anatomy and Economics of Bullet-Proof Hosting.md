---
type: "source"
kind: "paper"
title: "Platforms in Everything: Analyzing Ground-Truth Data on the Anatomy and Economics of Bullet-Proof Hosting"
author: ["Noroozian, Arman","Koenders, Jan","van Veldhuizen, Eelco","Ganan, Carlos H.","Alrwais, Sumayah","McCoy, Damon","van Eeten, Michel"]
issued: "2019"
publisher: "USENIX Association"
link: "https://www.usenix.org/conference/usenixsecurity19/presentation/noroozian"
accessed: 2026-10-15
tier: 1
areas: ["AI infrastructure security"]
topics: ["Bulletproof hosting and enforcement durability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Platforms in Everything: Analyzing Ground-Truth Data on the Anatomy and Economics of Bullet-Proof Hosting

**Provenance.** USENIX Security 2019 paper on seized MaxiDed records, found from the assigned question. Read the publisher abstract/BibTeX and search-indexed original-paper excerpts from Background and §9.1. Full PDF reading was blocked: USENIX and the author's copy exceeded the browser size limit; the smaller TU Delft copy repeatedly returned 502. This is a partial reading, not a verified reading of all tables.

**Who is behind it.** University security/economics researchers and two Dutch National High-Tech Crime Unit coauthors, with unusual access to seized business records. Investigators' participation strengthens access but gives an enforcement perspective. Funding acknowledgments were not reached.

## Facts

- The study uses "data extracted from its backend databases" (publisher abstract). As of 2019; original research on a seized platform. ^f1
- Background dates a "major transformation in 2011" toward abuse-enabling hosting; the domain existed from 2008 and enforcement occurred in May 2018 (Background, indexed author PDF). These dates imply roughly seven years of the described BPH model, rather than ten years of demonstrated criminal hosting. ^f2
- Individual server leases could end because "abuse complaints caused the upstream provider to terminate the lease early" (§9.1, indexed original paper). As of the seized records; original observation, contradicting a literal guarantee of uninterrupted server survival. ^f3

## Views

- Noroozian and coauthors argue that abundant upstream supply limits supplier-side disruption; thin margins make increased operating costs or platform removal more promising (abstract and contribution bullets). This is an intervention hypothesis, without a measured trial of cost pressure. ^v1

## Summary

MaxiDed matters because a bulletproof service can be a marketplace interposed between customers, resellers and ordinary hosting companies. Offshore incorporation did not establish the location of its servers. The relevant control boundary was spread across the business platform and the firms actually providing machines and connectivity.

The accessed material reports seizure of the platform's backend and analysis of its records. It places the abuse-enabling transformation in 2011 and the enforcement endpoint in May 2018. That supports a multiyear operational history, while the earlier domain registration alone does not establish the same business model. The paper also says upstream providers sometimes ended individual leases after complaints. A service that helps customers obtain replacements can therefore remain commercially available while particular deployments are interrupted.

The useful distinction is between organizational survival, resource survival and uninterrupted useful inference. Each needs its own clock. A platform can disappear while its rented servers remain active; a server can disappear while a client obtains another. Neither observation by itself demonstrates that a rogue model kept running continuously.

The authors' conclusions about supply abundance and slim margins suggest economic and platform interventions. They do not justify assuming that a single upstream takedown ends the wider market. The missing full reading should check the supply concentration, revenue assumptions and lease-duration distributions before these results enter a quantitative response model.

## Key numbers

- Domain from 2008; BPH transformation in 2011; enforcement May 2018 (Background).
- Full proceedings pp. 1341–1356 (publisher BibTeX).
- Indexed contribution excerpt estimates profits significantly below USD 280,000 over seven years; cost assumptions and sensitivity were not verified, so do not use this estimate for budgeting.

## Methods and limits

Seized internal records linked to external network information; one platform, historical data, and a partial reading here. No GPU rental evidence was reached. Full text is wanted from the open USENIX edition; the TU Delft wrapper separately restricts redistribution without permission, so its edition should not be reproduced without checking rights.

## Other versions

- [Publisher PDF](https://www.usenix.org/system/files/sec19-noroozian.pdf).
- [Author copy](https://anoroozian.nl/publications/pdf/Noroozian%20et%20al.%20-%202019%20-%20Platforms%20in%20Everything%20-%20Analyzing%20Ground-Truth%20Data%20on%20the%20Anatomy%20and%20Economics%20of%20Bullet-Proof%20Hosting.pdf).
- [TU Delft record](https://repository.tudelft.nl/record/uuid:b3520ba1-70a6-4475-8138-0ee258781198).

## Full-text upkeep — 2026-10-14

Complete USENIX paper PDF retrieved from official system/files route; no permissive text-reproduction license established.

Checked route: [https://www.usenix.org/system/files/sec19-noroozian.pdf](https://www.usenix.org/system/files/sec19-noroozian.pdf). The library does not contain a new complete reproduction from this pass.

## 2026-10-15 — codex-1 — gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Read the archived USENIX full text's abstract, §§4–5, §§9.1–9.2, §§12–13 and acknowledgments, plus selected supply-chain passages. Printed pages 1343–1344, 1350–1351 and 1353–1354 carry the principal additions below. This supersedes the original inability to inspect these passages, but is a targeted reading rather than a claim to have read every section or visually checked the tables. No new work or edition is introduced.

**Who is behind it.** Acknowledgments name support from the Dutch Ministry of Economic Affairs and SIDN, NSF award 1717062, DHS S&T FA8750-19-2-0009, and gifts from Comcast and Google (p. 1354). Access came through the Dutch investigative team. The authors report IRB approval and emphasize that establishing legal proof of criminal conduct is outside their study's purpose (§3).

### Facts

- The reconstructed administrative database covers "Jan.- 2011 to May-2018" (§4, p. 1343). Original seized-record study, as published in 2019. The authors checked source-code interpretation, compared records with a pre-seizure legal intercept, archived shop listings and selected payment data, and documented small internal inconsistencies (§§4–5, pp. 1343–1344). These checks support aggregate business analysis; they do not independently monitor customer computation. ^c1org-20261015-f1
- The lease analysis states that "2, 656 servers were deactivated prior to the expiry of their lease plan"; it separately reports 6,483 deactivated at normal expiry and 5,117 remaining active beyond their initial lease plan (§9.2, p. 1351). Original administrative-record endpoints for the historical dataset. These are server/lease records, not independently probed model uptime or a measured notice-to-stop distribution. The prose counts are used here; Table 4's layout-dependent subgroup values were not visually verified. ^c1org-20261015-f2
- The discussion reports 394 upstream providers, with "15 upstreams providing infrastructure for over 50% of the BP servers sold" (§13, p. 1353). Original author analysis of this platform's supply chain as published in 2019. Concentration and a long tail of substitutes coexist; this is not the concentration of the present hosting or GPU market. ^c1org-20261015-f3

### Views

- Noroozian and coauthors propose pressure on merchants, operating costs and the platform because substitute upstream providers and cryptocurrency adaptation weaken some earlier intervention routes (§13, pp. 1353–1354). Their accounting excludes unknown personnel, office and equipment costs. The mechanism is reasoned from one platform; the paper does not test an intervention or measure its effect on later reconstitution. ^c1org-20261015-v1

### Summary and limits

The primary text strengthens the distinction between a long-lived marketplace and durable individual resources. Some leases ended early after abuse complaints; many others reached expiry or extended beyond the initial term. The backend makes these resource histories visible, but records of a provisioned server cannot establish uninterrupted useful inference. The study also does not follow a customer population after the platform's takedown.

Its supply-chain result is more specific than either complete decentralization or a single obvious upstream choke point. Fifteen providers supplied over half the sold bulletproof servers, within 394 observed upstreams. Acting on concentrated suppliers could reach many resources while leaving replacements available. That is an interpretation of the recorded structure, not an experimentally measured enforcement yield.

The business data support hypotheses about incentives and intervention targets, subject to missing overhead costs and one-case selection. They supply no GPU inventory, AI customer test or verified extinction of all customer workloads. The archived full text now resolves access to the passages read here; other sections retain the original note's reading limits.
