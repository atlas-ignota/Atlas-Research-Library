---
type: source
kind: testimony
title: "Testimony of Andrew Witty, Chief Executive Officer, UnitedHealth Group Before the Senate Finance Committee"
author: ["Witty, Andrew"]
issued: 2024-05-01
publisher: "U.S. Senate Committee on Finance"
link: "https://www.finance.senate.gov/download/0501-witty-testimony&download=1"
accessed: 2026-10-12
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Shared-provider compromise and cascading service failure"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Testimony of Andrew Witty, Chief Executive Officer, UnitedHealth Group Before the Senate Finance Committee

**Provenance.** Six-page operator testimony read by the parallel Change Healthcare reader. On 2026-10-12 the full-text pass checked f1, f2 and v1 against the PDF; the quotes in f1 and f2 match (the encryption quote is on p. 2 and the Citrix/MFA account on p. 3). Correction: v1's location changed from pp. 3–5 to pp. 2–5, because the disconnection decision is on p. 2. Key numbers now give page locations, and Summary and Methods and limits were expanded. Full text: Testimony of Andrew Witty - Change Healthcare Senate Finance May 2024 - Full text.

**Who is behind it.** UnitedHealth's CEO explains and defends his company's response; not independent forensics.

## Facts
- February 21 ransomware was "encrypting Change’s systems so we could not access them" (pp. 2–3). Witty reports earlier entry through a credential-compromised Citrix portal without MFA. As of 2024-05-01; original executive account. ^f1
- By March 7, "99% of pre-incident pharmacies" could process claims; May 1 payment volume remained "86% of pre-incident levels" (p. 4). As of those dates; original operator metrics. ^f2

## Views
- Witty attributes containment to disconnection, while prioritizing pharmacy/payment/claims restoration and competitor routing (pp. 2–5). ^v1

## Summary
Dependency interruption harmed clients without demonstrated malware propagation into their networks. Restoration remained incomplete 70 days after ransomware despite infrastructure reconstruction and financial support.

This is the six-page written statement UnitedHealth Group's chief executive submitted for the Senate Finance Committee hearing of 1 May 2024 on the Change Healthcare attack. Witty gives the company's account of the intrusion. On 12 February, attackers used compromised credentials to enter a Change Healthcare Citrix remote-access portal that had no multi-factor authentication. They moved laterally, took data, and nine days later, on 21 February, deployed ALPHV/BlackCat ransomware that encrypted Change's systems. The company cut connectivity to Change's data centres without yet knowing the entry point. Witty presents this as the reason the malware never spread beyond Change, while admitting it was highly disruptive. He also says the decision to pay a ransom was his; the amount is not given here.

The statement organises recovery under three priorities: securing systems, keeping patients' access to care and medicine, and supporting providers' finances. Change's infrastructure was rebuilt from the ground up within weeks, with help from outside technology and security firms. Restoration went first to pharmacy, then to payments and claims. By 7 March, 99% of pre-incident pharmacies could process claims. Medical claims were near normal partly because providers had switched to other submission routes. Change's payment processing, about 6% of all payments, was at about 86% of pre-incident levels. As a workaround, volume was pushed to Change's competitors. By 26 April UnitedHealth had advanced more than $6.5 billion in accelerated payments and interest-free loans. Identifying the people whose data was taken was expected to take several months. Witty ends by backing mandatory minimum cybersecurity standards for health care, with funding for under-resourced providers.

## Key numbers
- 15 elapsed days to the March 7 pharmacy metric; 70 to May 1's 86% payment metric (p. 4; f2).
- Change Healthcare's payment processing represents "about 6% of all payments" (p. 4).
- Initial access on February 12; ransomware deployed "nine days later", on February 21 (pp. 2–3; f1).
- More than $6.5 billion advanced to providers as of April 26; about 34% of these loans went to safety-net hospitals and federally qualified health centers (p. 5).

## Methods and limits
Pharmacies able to process claims are not successfully filled prescriptions. Payment volume is not customer uptime. Company testimony supplies no independent harm audit. The account was given while the investigation was still going on ("our understanding may change", p. 3). The statement gives no ransom amount, data volume or number of people affected.
