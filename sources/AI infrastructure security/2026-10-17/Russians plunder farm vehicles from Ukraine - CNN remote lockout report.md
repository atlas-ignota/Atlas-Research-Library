---
type: source
kind: article
title: "Russians plunder $5M farm vehicles from Ukraine — to find they’ve been remotely disabled"
author: ["Fylyppov, Olexsandr","Lister, Tim"]
issued: 2022-05-01
publisher: "CNN (CNN Newsource republication at ABC17 News)"
link: "https://www.cnn.com/2022/05/01/europe/russia-farm-vehicles-ukraine-disabled-melitopol-intl/index.html"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["Hardware control authority and firmware recovery"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Russians plunder $5M farm vehicles from Ukraine — to find they’ve been remotely disabled

**Provenance.** CNN original reporting, read in its complete authorized [ABC17 republication](https://abc17news.com/news/national-world/cnn-europe-mideast-africa/2022/05/01/russians-plunder-5m-farm-vehicles-from-ukraine-to-find-theyve-been-remotely-disabled/). Found by a case-specific search. Headline, byline and publication date checked on that page; no identifier.

**Who is behind it.** CNN journalists reporting during the Russian invasion. The central source is an unnamed Melitopol contact, withheld for safety; the article does not provide a John Deere spokesperson, dealer statement, technical record or command log. Later stories attributing the command specifically to Deere are not independent corroboration of this account.

## Facts

- The contact reported 27 stolen machines in total: "in all 27 pieces of farm machinery" (paragraph beginning “The contact said the process began”). As of 2022-05-01; original interview reporting, unverified inventory. This is the theft count, not a confirmed count of remotely locked units. ^f1
- CNN reports GPS tracking of some equipment to Chechnya: "It was last tracked to the village of Zakhan Yurt in Chechnya" (tracking paragraph). As of 2022-05-01; original reporting based on contact, no track supplied. ^f2
- Its contact said stolen harvesters could not start: "the harvesters were locked remotely" (paragraph beginning “The equipment ferried to Chechnya”). As of 2022-05-01; original reported testimony. The article identifies neither the individual/entity issuing the command nor the authorization process. ^f3
- Circumvention was reportedly being attempted: "consultants in Russia who are trying to bypass the protection" (following paragraph). As of 2022-05-01; contact's qualified claim, not a demonstrated bypass or durable-lockout measurement. ^f4

## Views

- The unnamed contact speculates that resale as spare parts still yields value. CNN supplies no quantification of this residual value, recovery or eventual use. ^v1

## Summary

CNN describes a theft from the Agrotek dealership in occupied Melitopol and the subsequent inability to start at least the harvesters transported to Chechnya. Its reporting places the aggregate equipment value near $5 million and individual combines around $300,000, but these are contextual valuations rather than audited loss estimates. The 27-machine count covers the entire looted inventory; some equipment went to a nearby village, so it cannot safely be reused as the number remotely disabled in Chechnya.

The article connects remote control, GPS tracking and a reported no-start condition. It does not expose how a disable command reached the machine, the difference between hardware and software enforcement, whether a running machine could be stopped, which credentials were required, or whether a dealer rather than Deere held operational authority. The record supports a contemporaneously reported episode, with a substantial attribution limit: the key witness remains anonymous and no manufacturer or operator records are reproduced.

The final status is unresolved. CNN reports an apparent location at a farm near Grozny and a possible effort to obtain Russian consultants. It does not establish successful circumvention, subsequent recovery, a continuing no-start condition, or how many machines were tested. Repetitions of this article should therefore stay grouped as one evidentiary chain rather than become multiple confirmations of an effective manufacturer kill switch.

## Key numbers

- 27 stolen machines in the contact's account; an unreported subset transported to Chechnya (f1–f3).

## Methods and limits

- War-zone interviews and reported tracking, not a technical demonstration or machine-level audit. No authorization, invocation-frequency, false-lockout or eventual-bypass denominator.
