---
type: source
kind: report
title: "Russian and Moldovan National Pleads Guilty to Operating Illegal Botnet Proxy Service that Infected Tens of Thousands of Internet-Connected Devices Around the World"
author: ["U.S. Attorney’s Office, District of Puerto Rico"]
issued: 2023-11-14
publisher: "U.S. Department of Justice"
link: "https://www.justice.gov/usao-pr/pr/russian-and-moldovan-national-pleads-guilty-operating-illegal-botnet-proxy-service"
accessed: 2026-10-17
tier: 1
areas: ["AI infrastructure security"]
topics: ["Botnet and malware takedowns"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
license: "U.S. federal government-authored release"
---

# Russian and Moldovan National Pleads Guilty to Operating Illegal Botnet Proxy Service that Infected Tens of Thousands of Internet-Connected Devices Around the World

**Provenance.** Complete original DOJ release read in the browser; the helper's saved text was empty/challenge content. Found by the question's named case. The announcement describes a guilty plea and dismantlement; the plea agreement and docket were not retrieved.

**Who is behind it.** Prosecuting USAO and investigating FBI, assisted by Spanish and Dominican authorities and industry researchers. Primary for the announced action and plea; precise scale and operating history are attributed to court documents or the seller's website. The multi-platform infection claim is expressly attributed to online reports.

## Facts

- Court documents place malware development/deployment "from at least June 2019 through December 2022" (According to court documents). Announced November 2023; a minimum documented activity window, not the precise time all service access ceased. ^f1
- Sergei Makinin "pled guilty" on September 18, 2023 to three computer-damage counts (In connection with the operation). Plea date is distinct from the November 14 disclosure of dismantlement. ^f2
- The service sold access through proxx.io and proxx.net to buyers "seeking to hide their Internet activities" (According to court documents). Historical prosecutor account; the release does not name individual customers. ^f3
- The often-repeated **23,000** is advertising: the website "over 23,000" proxies, described as highly anonymous (A single customer). Seller claim repeated by DOJ; no sampling date, device deduplication or concurrency definition is published. ^f4
- A buyer could pay "hundreds of dollars a month" to route traffic through thousands of infected computers; Makinin acknowledged "at least $550,000" from the scheme (same paragraph). Pricing and admitted receipts, distinct from a customer count or victim-loss total. ^f5
- The FBI "today revealed" dismantlement on November 14; its scope was "limited to disabling the defendant’s infrastructure" (opening and scope paragraph). The release does not give an execution day, device-removal count or subsequent recovery curve. ^f6

## Views

- U.S. Attorney Stephen Muldrow presents the case as evidence that cross-border infrastructure does not put cybercriminals beyond prosecution. This is an enforcement message, not an estimate of ordinary investigation success or time to intervention. ^v1

## Summary

The release documents a for-profit proxy botnet and a guilty plea, while separating three clocks that later summaries often merge: activity described in court documents through December 2022, a September 2023 plea, and a November 2023 public dismantlement announcement. No exact technical disruption date is stated. The 23,000 figure comes from the seller's advertised proxy supply. DOJ describes thousands of infected devices, but gives neither a deduplicated device census nor simultaneous working exits.

Customers paid for concealing the origin of internet traffic. The report specifies a monthly spending scale and admitted seller proceeds, while leaving customer identities and traffic mix undisclosed. It says the action disabled the defendant's infrastructure and did not extend to owners' and users' information. This wording does not establish that each infection was removed. No primary follow-up showing IPStorm's return, or its permanent disappearance, was found in this run.

## Key numbers

- Over 23,000 advertised proxies; hundreds of dollars per month for a customer; at least $550,000 admitted scheme proceeds (f4–f5).
- Activity June 2019–December 2022; plea September 18, 2023; public dismantlement disclosure November 14, 2023 (f1–f2/f6).

## Methods and limits

Original official announcement, not the underlying plea/docket. Seller advertising and prosecutor descriptions remain separate. No post-action infection count, buyer roster, follow-up success rate or measured time to service restoration.
