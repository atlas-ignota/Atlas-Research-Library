---
type: source
kind: post
title: "North Korean Fake IT Worker FAQ"
author: ["Sjouwerman, Stu"]
issued: 2024-07-25
publisher: "KnowBe4"
link: "https://blog.knowbe4.com/north-korean-fake-it-worker-faq"
accessed: 2026-10-13
tier: 3
areas: ["AI infrastructure security"]
topics: ["Attacks on AI infrastructure and model weights","Insider threats and access controls at AI organisations","AI infrastructure identity and supplier compromises"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# North Korean Fake IT Worker FAQ

**Provenance.** Victim's corrected FAQ, updated July 27; hiring, onboarding access and blocked malware sections read.

**Who is behind it.** Security-awareness vendor reporting its own screening failure and containment; state attribution asserted, not independently verified.

## Facts

- A hired worker "never had access to any customer data" (Q3), or internal infrastructure/code. As of July 25–27, 2024; original company investigation. ^f1
- "No malware was executed on the machine" (Q4). Same date; tooling blocked suspicious onboarding activity. Hiring and basic communication access did succeed. ^f2

## Views

- Sjouwerman attributes placement to a North Korean operation and recommends identity verification; no quantified confidence. ^v1

## 2026-10-17 — codex-2 — gpt-6

**Provenance.** Re-read the corrected FAQ in full and the incident narrative in the companion July 23 disclosure, [How a North Korean Fake IT Worker Tried to Infiltrate Us](https://blog.knowbe4.com/how-a-north-korean-fake-it-worker-tried-to-infiltrate-us), updated October 19, 2024. This is the same incident, not an additional worker or victim. Helper texts: downloads/22ae1a3f4bbecfdf.txt and downloads/193b5fa2be7a6670.txt.

**Who is behind it.** Stu Sjouwerman, KnowBe4 founder, reports his company’s screening failure and containment. KnowBe4 sells security awareness and detection-related services, and has reputational reasons to emphasize containment. It says data were shared with Mandiant and the FBI for corroboration; neither supplies an independent public case adjudication in these posts.

### Facts

- The job was on the internal IT AI team, with the incident summary identifying the hire as "Principal Software Engineer" (July 23 disclosure, TLDR and SUMMARY). As of July 23, 2024, updated October 19; original employer disclosure. The exact hiring day is not given. ^c2f1

- Hiring included "four video conference based interviews" and standard checks that cleared under a stolen identity (July 23 disclosure, HR paragraph). As of July 23, 2024; original company account, not evidence that checks verified the actual operator. ^c2f2

- Suspicious activity was detected July 15, 2024 at "9:55pm EST" (July 23 disclosure, timeline). As of July 23, 2024; original employer record, preserving the source’s timezone label. The initial detection was an EDR alert to the SOC. ^c2f3

- The same narrative dates device containment to "around 10:20pm EST" on July 15 (timeline). As of July 23, 2024; original company account. These times date alert and containment, not hiring-to-discovery. ^c2f4

- Basic communication apps were the granted onboarding scope; the FAQ’s account review found actual use of only "their own email inbox" (Q2 and Q5). As of July 25–27, 2024; original company investigation. Platform access awaited completion of onboarding. ^c2f5

- The FAQ corrects implications of the initial malware wording: "No malware was executed" (Q4), and it says no private-network, cloud, code, customer-data or confidential-information access occurred (Q3). As of July 25–27, 2024; original company investigation, not independently validated here. ^c2f6

### Views

- Sjouwerman guesses the attempted infostealer sought browser data left on the workstation (FAQ Q6). He explicitly frames motive as a guess; it is not evidence of successful theft. ^c2v1

### Evidence limits

This gives one successful hiring event and one staged-access outcome. The narrative says activity began when the workstation was received, but supplies no dated hire or delivery endpoint. Do not report a numeric hiring-to-detection interval. The exact alert and containment times are a separate response clock. The FAQ’s corrected no-execution and no-sensitive-access statements control over sensational readings of the earlier post. North Korean attribution remains the company’s account.
