---
type: source
kind: paper
title: "Ransomware Economics: A Two-Step Approach To Model Ransom Paid"
author: ["Meurs, Tom", "Cartwright, Edward", "Cartwright, Anna", "Junger, Marianne", "Hoheisel, Raphael", "Tews, Erik", "Abhishta, Abhishta"]
issued: 2023-11-15
publisher: "2023 APWG Symposium on Electronic Crime Research (eCrime)"
link: "http://dx.doi.org/10.1109/ecrime61234.2023.10485506"
doi: "10.1109/ecrime61234.2023.10485506"
accessed: 2026-10-12
license: "IEEE copyright policy (https://doi.org/10.15223/policy-029)"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Insurance and incentives for grid and industrial cyber resilience","Risk compensation and moral hazard from protective capacity","Ransomware recovery, payment and attack-volume evidence"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Ransomware Economics: A Two-Step Approach To Model Ransom Paid

**Provenance.**
- **What it is.** A conference paper at APWG eCrime 2023. It won the Best Paper award, according to the University of Twente defence page.
- **Copies.** The APWG-hosted PDF (docs.apwg.org/ecrimeresearch/2023/20240079631286198.pdf). The submitted version is at ris.utwente.nl.
- **How found.** It is the source of the widely repeated "27 times less likely to pay" and "2.8×" figures. University of Twente press releases from 2024–2025 repeat them.
- **Reading.** A sub-agent read the full text, including Tables I–VI. I checked the key quotes myself.
- **Related.** Meurs's 2025 PhD thesis, *Double-Extortion Ransomware: A Study of Cybercriminal Profit, Effort, and Risk*, was not read.

**Who is behind it.**
- **Authors and data.** Researchers at the University of Twente, De Montfort University and Oxford Brookes University. Meurs also works with the Dutch Police Cybercrime Unit East-Netherlands, according to the defence page.
- **Possible bias.** The authors are close to law enforcement. The paper also says an incident-response (IR) company "was involved in reviewing the paper to exclude potentially malicious information" (§VII).

## Facts
- **Data.** 525 Dutch Police reports from 2019–2022, plus 116 cases from one IR company. After de-duplication this gives 481 successful attacks on companies, 430 used in the descriptive analysis and 382 in the regression (§III). ^f1
- **Backups predict whether victims pay.** "The presence of recoverable backups significantly diminishes the likelihood of payment … However, recoverable backups do not appear to influence the ransom amount paid" (§IV.C).
  - The text prints the full-backup coefficient as "β=3.31". Table V gives the zero-hurdle coefficient as −3.31. exp(3.31) ≈ 27 is the source of the "27 times" claim. That figure is an odds ratio against victims with no backups, not a ratio of probabilities.

  ^f2
- **Raw payment rates by backup status.** Victims "having recoverable backups" paid in "only 11% of cases" (§IV.A). Table III, as relayed by the sub-agent, gives 27% for no backups and 58% where backups existed but could not be restored. ^f3
- **Insurance raises how much is paid, not whether.** "victims with insurance do not appear to be more inclined to pay the ransom … Nonetheless, they do pay larger ransom amounts … insurance leads to 2.7 times larger ransom paid" (§IV.C). The abstract says "2.8 times". ^f4
- **The paper's figures are inconsistent.**
  - Insurance: the abstract says 2.8× and the body says 2.7×.
  - Exfiltration: the abstract says data exfiltration gives "a 5.5 times increase in the ransom", but §I and §IV give 4.4×, which matches the coefficient (exp(1.49) ≈ 4.4).
  - Press releases attribute the 5.5× figure to insurance in double extortion, which the paper does not support.

  ^f5
- **Attackers target backups.** "attackers actively seek out and delete backups to discourage victims from relying on them … currently most criminals encrypt and exfiltrate files, threatening publication if no payment is made, imposing costs regardless of backups" (§II). ^f6

## Views
- **On insurance.** The authors suggest the insurance effect may reflect "exposed moral hazard: since someone else is paying for the victim, the victim is willing to pay a larger amount". They note that moral hazard "would also imply a larger proportion of victims be willing to pay the ransom", which they do not observe (§V). ^v1

## Summary
The paper uses a hurdle model on police and IR cases. The first step is a logit for whether the victim pays; the second is a negative-binomial model for how much.

- **Backups.** Recoverable backups sharply reduce the odds that a victim pays. This is recovery capacity denying the attacker a payoff.
- **Insurance.** Insurance raises the amount paid, when a victim pays, but not the probability of paying. That fits partial moral hazard.
- **Exfiltration.** Data theft raises the ransom.

The data contain only successful attacks on victims. There is no non-victim comparison group, so the paper cannot say whether backups or insurance change how often attacks happen.

The paper also documents attackers' response: deleting backups and adding exfiltration so that they impose costs "regardless of backups". This is the payoff-denial pattern seen at industry level ([[Total Ransomware Payments Stagnate for Second Consecutive Year, While Attacks Escalate]]). Recovery capacity cuts payment at the payment step. Determined attackers then adapt their methods rather than stop.

## Key numbers
- 481 unique attacks; 430 in the descriptive analysis; 382 in the regression (§III).
- Payment rate 11% with fully recoverable backups, 27% with none, 58% where backups failed to restore (Table III, per the sub-agent).
- Fully recoverable backups: coefficient −3.31, odds ratio about 27 (Table V).
- Insurance raises the ransom paid about 2.7–2.8×; exfiltration about 4.4× (body) or 5.5× (abstract).
- Insured victims paid 44% of the time and uninsured victims 24%. Average payments were €708,105 and €133,016. These are descriptive figures relayed by the sub-agent.

## Methods and limits
- Mostly Dutch cases, coded by one person.
- The endogeneity of the ransom price is not modelled.
- Police and IR cases differ: 52% of IR cases paid against 21% of police-only cases.
- There are no data on attack frequency.
