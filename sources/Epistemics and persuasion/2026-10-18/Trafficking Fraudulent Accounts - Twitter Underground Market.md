---
type: "source"
kind: "paper"
title: "Trafficking Fraudulent Accounts: The Role of the Underground Market in Twitter Spam and Abuse"
author: ["Thomas, Kurt","McCoy, Damon","Grier, Chris","Kolcz, Alek","Paxson, Vern"]
issued: "2013"
publisher: "USENIX Association"
link: "https://www.usenix.org/conference/usenixsecurity13/technical-sessions/paper/thomas"
accessed: 2026-10-19
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Personhood credential transfer and Worldcoin security audits"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Trafficking Fraudulent Accounts: The Role of the Underground Market in Twitter Spam and Abuse

**Provenance.** Original USENIX Security 2013 paper; publisher bibliography and author-hosted PDF read. Found through the later account-market paper. PDF: https://damonmccoy.com/papers/USENIXtwitteraccountpaper.pdf. Pages below are PDF/printed paper pages, not proceedings pagination (195–210). No DOI found.

**Who is behind it.** Berkeley, George Mason and ICSI researchers, with Twitter staff and privileged platform cooperation. This enables intervention evidence but is not an independent audit of Twitter.

## Facts
- Actual bulk purchases cost $0.01–$0.20 per Twitter account, median $0.04: "$0.01 to $0.20" (§3.3, p. 4). June 2012–April 2013; original purchase records, not current prices or KYC/blue-check credentials. ^f1
- Accounts were stockpiled a "median of 31 days" (§4.4, p. 8). Same period; original measurements. ^f2
- Before intervention, "only 8%" of purchased dormant accounts were suspended by analysis time (§4.4, p. 8); not an abuse-to-suspension latency estimate. Original. ^f3
- Immediately after coordinated intervention, 90% of 14,067 newly purchased accounts were already suspended; two weeks later, "only 54%" of 6,879 were (§7.2, p. 14). Original experiment; recovery clock, not individual detection speed. ^f4

## Views
- The authors recommend registration-time detection because dormant inventory escapes behavior-based defenses (§4.5/§7). ^v1

## Summary
The paper studies the supply side of Twitter abuse through repeated purchases from 27 account merchants during June 2012-April 2013. Researchers combined public merchant discovery and purchasing with privileged Twitter data and cooperation. This gives the study unusually direct evidence about supplied accounts and a real enforcement intervention, while making its methods different from a public-listing crawl or an independent platform audit (sections 2.4 and 3).

Observed purchase prices ranged from $0.01 to $0.20 per account, with a median of $0.04 (section 3.3, paper p. 4). Merchant inventories were often aged: median registration-to-purchase time was 31 days. Only 8% of purchased dormant accounts were suspended by analysis time after the authors excluded accounts resold and used for spam (section 4.4, paper p. 8). These findings concern the sampled inventory, with merchant selection and differing observation times; they are not current credential prices or an abuse-to-detection latency estimate.

The coordinated intervention shows both immediate disruption and recovery. Of 14,067 accounts purchased immediately afterward, 90% were suspended on arrival. Two weeks later, 54% of 6,879 newly purchased accounts were suspended on arrival (section 7.2, paper p. 14). The authors argue for registration-time defenses that target dormant inventory before abuse begins. The paper's purchase totals differ between the introduction and section 3.2, and the companion preserves that discrepancy. Its historical Twitter accounts, nonrandom merchants, privileged platform access, and lack of a verified-account subgroup limit transfer to modern KYC or personhood credentials.

## Key numbers
- 27 sampled merchants; June 2012-April 2013 purchase window (section 3.2, paper p. 3).
- $0.01-$0.20 per purchased account; median $0.04 (section 3.3, paper p. 4; original f1).
- Median registration-to-purchase age 31 days; 8% of sampled dormant accounts suspended by analysis time (section 4.4, paper p. 8; original f2/f3).
- 90% of 14,067 accounts suspended on arrival immediately after intervention; 54% of 6,879 two weeks afterward (section 7.2, paper p. 14; original f4).

## Methods and limits
- Nonrandom sellers; paper inconsistently reports 120,019 versus 121,027 purchases. No verified-account subgroup or modern KYC test.
