---
type: source
kind: paper
title: "Assessing the Aftermath: the Effects of a Global Takedown against DDoS-for-hire Services"
author: ["Vu, Anh V.", "Collier, Ben", "Thomas, Daniel R.", "Kristoff, John", "Clayton, Richard", "Hutchings, Alice"]
issued: 2025-02-07
publisher: "arXiv"
link: "http://arxiv.org/abs/2502.04753"
arxiv: "2502.04753"
accessed: 2026-10-12
tier: 2
areas: ["AI infrastructure security"]
topics: ["Botnet and malware takedowns","Durability and rebound after botnet takedowns"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Assessing the Aftermath - the Effects of a Global Takedown against DDoS-for-hire Services

**Provenance.**
- **What it is.** A paper evaluating the December 2022 and May 2023 law-enforcement takedowns of DDoS-for-hire ("booter") websites.
- **Versions.** The arXiv preprint (2502.04753, February 2025) was accepted to USENIX Security 2025 (proceedings pp. 3595–3612; `usenix.org/conference/usenixsecurity25/presentation/vu`).
- **Copy read.** The PDF at `dataplane.org/jtk/publications/vu2025assessing.pdf`, downloaded with `fetch-source`.
- **How found and read.** Found by web search. A sub-agent read it in full; I checked the quotes below against the extracted text. Page numbers are those of that PDF.

**Who is behind it.**
- **Authors.** Cambridge (Vu, Clayton, Hutchings), Edinburgh (Collier), Strathclyde (Thomas) and the University of Illinois Chicago (Kristoff).
- **Funding.** The European Research Council.
- **Conflict of interest.** The authors helped run the operation they evaluate: "This was carried out in collaboration with academics (some of the authors) and private industry" (§2.2). Seized domains were "redirected to a landing page hosted by us" (§3.1).
- **Data access.** Data are shared on request only.

## Facts

- **First wave (December 2022):** "49 domains of the 48 largest booters seized by the FBI, taking offline half of the booters operational at that time" (§2.2, p. 3). ^f1
- **They came back fast:** "Among seized booters, 23 (48%) did not return, while 25 (52%) resurrected in subsequent days (median 19 hours, mean 66 hours)" (§4.1, p. 6). In the second wave (May 2023), "All 11 seized booters this time reappeared under new domains closely resembling old ones, with the resurrection median of 42 hours" (§4.1, p. 7). For booters hit in both waves, "the reinstallation median is just 1 hour" (p. 7). ^f2
- **But lost their customers:** visits to seized domains fell "by 80-90%, from around 20-25k per day to 2.5k after two weeks and to near zero after one year" (§5.1, p. 9). Traffic to the revived domains was "still around 80-90% less than the prior traffic to the seized domains" (§5.1, p. 10). ^f3
- **The second wave did little:** after it, "traffic quickly recovered after 2 weeks, showing a mild effect" (§5.1, p. 10). ^f4
- **Attack volume rebounded within six weeks:** honeypot data showed a "drop in weekly attack counts from around 45k to 25k … This endured for about six weeks until February 2023, when the attack counts rebounded and even surpassed the prior levels" (§5.2, p. 10). ^f5
- **Big players survived:** the "two major booters (accounting for over 50% of self-reported attacks) survived both takedowns". The market "did not follow the 'monopoly effect' seen in the 2018 takedowns" (§5.2, p. 12). ^f6
- **Deception sites:** the UK National Crime Agency's fake booter sites drew "7 001 web visits to the 'fake' domains during two months around the 1st wave" and "became mostly inactive after about one week" (§5.1, p. 10). ^f7

## Views

- "suppressing the supply alone may not suffice, as the demand likely persists in the long run"; "takedowns tend to cause market exit for only weakly-enrolled players, or a larger number of waves are required" (§6, p. 14). ^v1
- "Disruption efforts, such as takedowns, arrests, and legal threats, may function more as deterrents rather than long-lasting solutions." They can make services "less accessible, less reliable, less advertisable, less trustworthy, and harder to run" (§7, p. 14). ^v2
- "Shifting such attacks from a volume crime market to a problem of skilled individuals would itself be a significant policy 'win'" (§7). ^v3
- The authors caution that seasonal effects confound the measurement: "The impact may thus reflect a combined 'upper bound' effect of all events, yet it remains short-lived" (§5.2, p. 12). ^v4

## Summary

The FBI, the UK NCA and Dutch police seized the domains of most large booter services in December 2022 and of 11 more in May 2023, alongside arrests, decoy sites and adverts. The authors, who helped run the operation, combine visit logs from the splash page that seized domains pointed to, Similarweb estimates, three DDoS attack datasets, booters' self-reported counters, forum posts and Telegram channels. They fit interrupted time-series models.

The infrastructure came back almost at once: half the first-wave booters were back within about a day, and every second-wave booter within about two days. The fastest operators returned in an hour. But the customers did not fully follow: traffic to revived sites stayed 80–90% below the old ones, and about half the first-wave booters never returned. Attack volume fell by roughly a third to a half for about six weeks, then recovered past previous levels. The second wave had no measurable effect on attacks. The authors conclude that takedowns add friction and deter marginal players and users, but cannot remove a market while demand persists. Repeated waves have diminishing returns.

## Key numbers

- First wave: 49 domains, 48 booters (p. 3); 48% never returned; median return 19 hours (p. 6; ^f2).
- Second wave: 11 of 11 returned, median 42 hours; 1-hour median for repeat targets (p. 7; ^f2).
- Visits to seized domains −80–90% (p. 9; ^f3).
- Attack drop: from about 45,000 to 25,000 a week for about six weeks (p. 10; ^f5).

## Methods and limits

- The honeypots see only UDP reflection attacks. Christmas seasonality confounds the first wave.
- Return samples are too small for statistical tests. Similarweb figures are estimates.
- The authors are evaluating an operation they took part in.
