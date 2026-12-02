---
type: source
kind: testimony
title: "Waymo response to Senator Edward Markey's questions on remote assistance (letter of February 17, 2026)"
author: ["McNamara, Ryan", "Waymo"]
issued: 2026-02-17
publisher: "Waymo"
link: "https://storage.googleapis.com/waymo-prod-cdn/uploads/680a27f89a3aae48977db655a5f45005-Sen._Markey_RA_Letter_Waymo__Response.pdf"
accessed: 2026-10-12
tier: 2
areas: ["Robotics and autonomous weapons", "Cyber and infrastructure resilience"]
topics: ["Remote assistance for driverless vehicles"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Waymo response to Senator Markey on remote assistance (February 2026)

**Provenance.**
- A ten-page letter dated 17 February 2026 from Ryan McNamara (Waymo's Vice President and Global Head of Operations) to Senator Edward Markey. It answers questions from the Senator dated 3 February 2026 and is published as a PDF on Waymo's content server. The letter has no formal title, so the title here is descriptive. The Senator's letter of questions was not read.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read all ten pages with `fetch-source` and checked the draft's four quoted phrases and their page numbers; all held. Every quote below was also checked.
- The PDF's text layer contains stray zero-width characters, and the quotes below drop them.
- Lowered from tier 1 to 2: a short first-party disclosure.

**Who is behind it.**
- The operator describing its own remote-assistance (RA) operation to a senator who was scrutinising it. The letter calls itself transparent but withholds request rates, operator-to-vehicle ratios, procedures and system boundaries as confidential business information (pp. 9–10).
- Nothing in it is independently verified. It repeatedly contrasts Waymo with "other systems that may rely on teleoperators or remote drivers" (p. 1), a competitive framing.
- The letter does not mention the December 2025 San Francisco outage. The only "outage" it discusses is an operations-centre outage (p. 8).

## Facts

- **Fleet scale (as of February 2026, Waymo's figures).** "We operate a fleet of over 3,000 vehicles across six major U.S. cities", with more than 400,000 paid trips per week (p. 1) and "4 million fully autonomous miles every week" (p. 5). ^f1
- **RA is request-driven, not continuous supervision.** RA agents "do not continuously monitor a vehicle" (p. 2). They respond to requests from the automated driving system (ADS). "The ADS can also reject RA suggestions if it deems it appropriate" (p. 3). "Most of the time, the ADS resolves its question on its own" (p. 3). The average time from request to advice "is a matter of seconds" (pp. 3, 6). No distribution or worst case is given. ^f2
- **A narrow remote-motion tool.** Waymo says it "has not used remote driving" (p. 4). An Event Response Team (ERT) agent, all of whom are U.S.-based, could prompt a stopped AV "to move forward at 2 mph for a short distance at fixed steering angles to exit the travel lane" on a high-speed road. "To date, this functionality has never been used outside of training" (p. 4). ^f3
- **Request frequency.** "The frequency of requests does not grow in a 1-1 ratio with vehicle miles", and Waymo says the raw number of requests "is not material to understanding the performance of the" ADS (p. 4). It declined to give the requested per-mile or per-trip rates (pp. 9–10). ^f4
- **Staffing.** Four "geographically redundant" sites: Arizona, Michigan and two cities in the Philippines (p. 5). "At any given time, there are approximately 70 Remote Assistance agents on duty worldwide." "Approximately half of our RA agents are located in the United States", including the entire ERT, and the other half are in the Philippines (p. 5). ^f5
- **Latency.** Question 1(f) asked for average and worst-case latency by centre. The answer gives medians only: "Median one-way latency is approximately 150 milliseconds for U.S. based centers and 250 milliseconds for RA based abroad" (p. 6). Waymo defines latency as transmission time, "distinct from the time for a request to be assigned, reviewed, and issued a response" (p. 6). It says the ADS is designed to find a safe place to pull over if agents cannot keep a stable connection (p. 6). ^f6
- **Loss of the RA link.** "In the event communications with RA are lost, Waymo’s vehicles are capable of continuing to drive safely to find an appropriate place to pull over" (p. 8). On site failure: "If one center experiences an outage, work is automatically reassigned to another facility" (p. 8). These are design statements; no test results are given. ^f7
- **Data withheld.** Waymo treats "granular incident-level logs, internal operational manuals, operator-to-vehicle ratios, and specific system boundaries" as confidential business information. It also declines to provide its "internal Standard Operating Procedures (SOPs) and fallback protocols" (pp. 9–10). ^f8
- **Agent management.** Performance is measured by correctness and handling time. Shifts are staggered (e.g. 5 AM–2 PM). "Waymo imposes instant decertification for mistakes", and all agents are recertified every six months (p. 9). ^f9

## Views

- **Waymo (McNamara): RA is not teleoperation.** "It is critical to distinguish Waymo’s architecture from other systems that may rely on teleoperators or remote drivers" (p. 1). The onboard system "remains the primary, real-time authority for safe operation" (p. 3). McNamara rejects the Senator's comparison with aircraft dispatchers, drawing on McNamara's own service as a U.S. Naval Aviator (p. 1). ^v1
- **Waymo: distance does not drive latency.** "physical distance is significantly less important than network distance" (p. 6). Waymo says its U.S. centres, more than 1,000 miles apart, have the same latency. ^v2
- **Waymo: disclosure would harm it.** Releasing the withheld data would cause "competitive harm to Waymo’s position in a highly contested global market as well as a national security risk" (p. 10). ^v3

## Summary

Senator Markey asked Waymo detailed questions about its remote-assistance operation: roles, tele-driving, request rates, staffing and locations, latency, licensing, screening, cybersecurity and logging. Waymo's answer, signed by its head of operations, has two aims. One is to show that remote assistance is advisory and request-driven, not remote driving: the onboard system keeps control, can reject advice, and resolves most of its own queries before an agent answers. The other is to give enough operational detail to reassure without disclosing performance data.

The most useful disclosures are scale figures. Roughly 70 agents are on duty at any time worldwide, half of them in the Philippines, for a fleet of over 3,000 vehicles. That is on the order of one on-duty agent per 40 or more vehicles, if the fleet figure is all vehicles in service; this division is the importer's arithmetic, not a figure Waymo gives. The letter also gives median one-way latency, describes four redundant sites with automatic failover, and says vehicles pull over if the RA link is lost.

What the letter does not provide matters as much. It gives no request rates, no worst-case or tail latency, no operator-to-vehicle ratio, no fallback procedures, no surge-capacity figures and no account of the December 2025 San Francisco outage. Three days after that outage, Waymo had attributed congestion partly to a backlog of confirmation requests ([[Autonomously navigating the real world - lessons from the PG&E outage]]). The letter does not connect its staffing figures to that event. On surges it says only that, when a centre fails, "additional agents can be deployed when needed" (p. 8), with no numbers.

## Key numbers

- Fleet of over 3,000 vehicles in six U.S. cities; more than 400,000 paid trips per week (p. 1); more than 4 million autonomous miles per week (p. 5).
- About 70 RA agents on duty worldwide at any time; about half in the U.S. and half in the Philippines; four sites (p. 5).
- Median one-way latency of about 150 ms from U.S. centres and 250 ms from abroad (p. 6). Collision-confirmation alerts are designed to reach operators in about 100 ms (p. 6).
- Remote nudge tool: 2 mph, fixed steering angles, never used outside training (p. 4).
- 45% of RA agents are drug and alcohol tested at random every three months (p. 7); retraining or recertification every six months (pp. 5, 9).

## Methods and limits

- Self-report by the operator in answer to a senator; no data, logs or audit reports are attached.
- Medians and averages only ("a matter of seconds"); nothing on tails or worst cases, even though worst-case latency was explicitly asked for.
- The "approximately 70 on duty" figure is a point estimate with no breakdown by time of day, by city, or by surge staffing. The letter says staffing is planned from internal request metrics by "city, time of day, and trip/mileage projections" (p. 4).
- The fallback claims (pull over on link loss, automatic reassignment between centres) are design intentions with no test or incident evidence.
- Silent on the 20 December 2025 outage, though it was written eight weeks after it.
