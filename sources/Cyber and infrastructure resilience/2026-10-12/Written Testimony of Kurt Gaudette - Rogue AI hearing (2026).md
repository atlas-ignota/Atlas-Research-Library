---
type: source
kind: testimony
title: "Written Testimony of Kurt Gaudette: Rogue AI: Securing the Homeland Against AI Agent Attacks"
author: ["Gaudette, Kurt"]
issued: 2026-09-30
publisher: "United States Senate Committee on Homeland Security and Governmental Affairs"
link: "https://www.hsgac.senate.gov/subcommittees/dmdcc/hearings/rogue-ai-securing-the-homeland-against-ai-agent-attacks/kurt-gaudette-testimony-2/"
accessed: 2026-10-12
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["AI-assisted attacks on industrial control systems and utilities", "AI agent incident record", "AI-assisted cyber misuse incidents"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Written Testimony of Kurt Gaudette: Rogue AI hearing

**Provenance.** Nine-page written testimony, read in full from the [official September 30 hearing page](https://www.hsgac.senate.gov/subcommittees/dmdcc/hearings/rogue-ai-securing-the-homeland-against-ai-agent-attacks/). The note's link redirects to the PDF at https://www.hsgac.senate.gov/wp-content/uploads/Kurt-Gaudette-Testimony-1.pdf (9 unnumbered pages). Full text, made by the claude-1 fulltext pass on 2026-10-12, which rechecked every quote below: Written Testimony of Kurt Gaudette - Rogue AI hearing (2026) - Full text.

**Who is behind it.** Gaudette identifies himself as Dragos's senior vice president of Intelligence & Services, who "served over 30 years in the U.S. military and the intelligence community", including the Air Force and NSA (p.1). He reports his firm's investigations and advocates funding, monitoring and a national OT response plan. Dragos sells the security services and products those recommendations support. The unnamed gas-utility case lacks a released forensic appendix.

## Facts

- In the SADM water-utility case, "Roughly 2,800 login attempts were rejected" (p.4). No underlying industrial access was obtained. As of the early-2026 intrusion, reported 2026-09-30; original later Dragos account of the same incident as [[AI-Assisted Compromise of Mexican Water Utility with OT Implications]], not a new case. ^f1
- At an unnamed gas utility, an attacker used a commercial AI coding assistant to access a compromised firewall "with valid administrative credentials rather than by exploiting a vulnerability" (p.4). An incorrect configuration action "rendered the device unresponsive" and disrupted site-to-site connectivity (p.4). As of 2026-09-30; original Dragos investigation account, incident date and model not disclosed. ^f2
- Comparing those two intrusions, Gaudette states: "Neither reached OT" (p.5). In the gas case the attacker did not gain routed internal-network access and could not regain access after the firewall went offline. As of 2026-09-30; original investigator's scoped negative finding. ^f3
- Dragos was unaware of AI-generated malware causing "physical impact to an industrial process" (p.5). This is a statement about its knowledge, not proof that no undiscovered incident exists. As of 2026-09-30; original Dragos assessment. ^f4

## Views

- Gaudette argues AI lowers knowledge and financial barriers without yet increasing what these observed methods accomplish against well-defended OT (pp.3–5). The two described adversarial cases support target recognition and perimeter risk; laboratory exploitation and internal red-team examples are separate evidence. No numerical confidence is assigned. ^v1
- He urges operators to implement the SANS Five ICS Cybersecurity Critical Controls (§III, p.7). His formal recommendations (§IV, pp.8–9) are continued information-sharing authorities and liability protections, including reauthorizing "CISA 2015" in some form; resources and grants for small utilities; and a unified national OT/ICS incident response plan. His reasoning is that faster attacks increase the cost of missing visibility and response capacity. These are proposals, not documented national adoption. ^v2

## Summary

The testimony's introductory claim that Dragos has observed AI-assisted OT targeting is supported by narrower case accounts. The water incident is the SADM enterprise intrusion that Dragos had already described (see [[AI-Assisted Compromise of Mexican Water Utility with OT Implications]]); the testimony itself dates the campaign only "In early 2026" (p.4) and cites the Dragos blog in footnote 6. The model recognized an industrially relevant interface and pursued access, but the credentials did not work. The testimony adds a rough count of rejected logins, while retaining the conclusion that the industrial boundary held.

The gas-utility case is distinct and useful. An attacker with legitimate administrative credentials used an AI coding assistant against a perimeter firewall. The assistant's erroneous change made the device unresponsive and disrupted utility network connectivity. This is an observed adverse operational consequence attributed to AI-assisted intrusion activity. It is not evidence of a controlled gas-process manipulation: the investigator says the attacker never reached the internal network or an ICS asset. Neither the victim, model nor occurrence date is disclosed.

Gaudette separates these field cases from authorized experiments, internal vulnerability research and forecasts. The WAGO exploit adaptation he cites was a security research exercise; his firm's red-team controller access involved supplied industrial context. Those examples cannot be counted as additional adversarial incidents.

The testimony supports urgency about perimeter exposure and AI-assisted target selection, while limiting claims about demonstrated destructive capability. Its statement that Dragos knows of no confirmed AI-generated industrial-process impact is particularly important when citing the hearing. Absence of public verification is not assurance of safety, but a pitch should keep observed disruption, attempted industrial access and future physical hazards distinct.

## Key numbers

- Roughly 2,800 rejected SADM login attempts (p.4; Facts f1).
- Two adversarial case narratives; neither reached OT (pp.4–5; Facts f1–f3). This is not an industry-wide success denominator.
- September 30, 2026 (the hearing date printed on p.1) is the reporting cutoff for the negative physical-impact assessment on p.5 (Facts f4).

## Methods and limits

- Firsthand vendor testimony drawing on operator logs and recovered artifacts for SADM, with much less public detail for the gas case.
- No public gas-incident model sessions, transaction logs, independent victim statement or causal reconstruction. The AI attribution is an investigator claim whose basis cannot be reproduced from this document.
- Authorized tests and predictions elsewhere in the testimony are not additional incidents.
