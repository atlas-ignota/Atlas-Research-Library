---
type: source
kind: paper
title: "Throttling Twitter: An Emerging Censorship Technique in Russia"
author: ["Xue, Diwen", "Ramesh, Reethika", "ValdikSS", "Evdokimov, Leonid", "Viktorov, Andrey", "Jain, Arham", "Wustrow, Eric", "Basso, Simone", "Ensafi, Roya"]
issued: 2021-11-02
publisher: "Proceedings of the 21st ACM Internet Measurement Conference"
link: "https://doi.org/10.1145/3487552.3487858"
doi: "10.1145/3487552.3487858"
accessed: 2026-10-17
license: "bib reports CC BY 4.0 for the published version; retrieved author PDF has narrower terms"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Internet shutdown execution and residual connectivity"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Throttling Twitter: An Emerging Censorship Technique in Russia

**Provenance.** Read the authors' [nine-page PDF](https://censoredplanet.org/assets/throttling-imc-paper.pdf), including §§4–7 and Appendix A.1; visually checked Figure 2 and its data box. `bib` identifies this work but omits the subtitle and mangles ValdikSS; the PDF supplies the full title and byline. The publisher PDF returned HTTP 403. No full-text reproduction: the retrieved PDF says “For all other uses, contact the owner/author(s).” Its personal/classroom-use permission is narrower than the CC BY metadata returned for the publisher's version.

**Who is behind it.** University of Michigan, Colorado Boulder, OONI and independent Russian network researchers/activists. Original controlled and crowdsourced measurements, openly described ethics and consent. They advocate censorship circumvention; attribution of equipment ownership also uses official statements and community reports, rather than access to Roskomnadzor's control plane.

## Facts
- **Government claim, not measured coverage:** Roskomnadzor announced throttling on 10 March 2021 and claimed 100% of mobile and 50% of fixed services (§4, citing [official notice](https://rkn.gov.ru/news/rsoc/news73464.htm), unavailable directly here). The independent dataset includes “34,016 measurements” showing slowdown from 401 Russian ASes, 11 March–19 May 2021 (§4). Figure 2's box gives 34,016/125,164 requests and 401/1,752 Russian ASes; these must not be converted to a national user/traffic share: the figure includes non-Russian observations and does not clearly define those denominators in the prose. Original volunteer tests compare an image fetched from Twitter with a non-Twitter control. ^f1
- Eight local vantage points supported controlled replay; seven initially showed throttling (§5). Bit-inverted control replays separated content-triggered filtering from baseline bandwidth; affected upload/download replays converged between “130 kbps and 150 kbps” (§5). This is retained throughput, not a percentage of requests or users entirely cut off. Tele2's generally slow upload was excluded from the Twitter-specific upload analysis (§6.1). ^f2
- The trigger was “TLS SNI” (§4), naming Twitter-related domains in a ClientHello (§6.2–6.3). Replays used a university server rather than Twitter (§5): changing the destination server did not remove the content trigger. Connections had to originate locally; ordinary outside-initiated tests against 1,297 Russian echo servers did not detect it (§6.5). Original experiments, March–May 2021. ^f3
- TTL-limited experiments placed throttlers within the first “five hops” of all seven affected vantage points; in measurable cases ISP blockpage devices appeared at hops 5–8 (§6.4). Separate device placement and uniform behavior supported centralized coordination; this is not physical inspection of TSPU boxes. Original 2021 measurements. ^f4
- Early loose hostname matching also affected “reddit.com and microsoft.com” (§6.3, repeating contemporary reports). Appendix A.1 dates the t.co-rule correction to 11 March; the authors' later tests found the overbroad twitter.com suffix rule corrected by 2 April. They measured throttling of abs.twimg.com, which supplies functional JavaScript, beyond the regulator's stated media-only scope. Original tests plus attributed collateral reports. ^f5
- Continuous measurements observed fixed-line throttling removed on 17 May 2021 at about “16:40” Moscow time (Appendix A.1), before the 17:00 regulator statement. Mobile throttling continued at submission; there is no measured final mobile endpoint here. OBIT had an approximately two-day interruption in throttling from 19 March; some paths were stochastic (§6.7). Original observations, distinct from the regulator's announced schedule. ^f6

## Views
- Xue and colleagues verified several packet-level evasions and encrypted proxy/VPN bypasses (§7), while judging these difficult for ordinary users to adopt; they recommend encrypted ClientHello support. They interpret Twitter's reported content removals as coercive success (§8), but the removal proportion comes from regulator reporting and is not a causal user-behavior experiment. ^v1

## Summary
This study establishes intentional, hostname-triggered traffic policing through a combination of volunteer image-download comparisons and controlled packet replay. Seven initially affected local vantage points allowed the researchers to change packet features, inspect both endpoints' captures, and locate filtering along the path. The cap slowed rather than uniformly severed connections; it could affect application code as well as images and video. TLS hostname inspection continued to recognize the target when traffic was replayed to a different server.

The reported national mobile/fixed percentages are the regulator's deployment claim. The study's own coverage demonstrates affected networks but does not estimate the population fraction unable to use Twitter. Filtering was inconsistent over time, and fixed-line relief had a measured time distinct from the public announcement. Successful laboratory evasions demonstrate specific weaknesses in the 2021 implementation, not universal or permanent bypass. The 2022 TSPU paper supplies later deployment fingerprints and shows that some 2021 evasions had been patched.

## Key numbers
- 34,016 affected measurements / 401 Russian ASes, 11 March–19 May; §4/Figure 2.
- Seven initially affected controlled vantage points out of eight; §5.
- Approximately 130–150 kbps retained throughput; §5.

## Methods and limits
Self-selected volunteers, eight controlled vantage points and variable routing; no national user weighting. Figure 2's box and plotted axes were visually inspected, but no CDF coordinates were digitized. Regulator notices were read only as quotations/citations in this work. TSPU attribution combines measurements with external testimony; see [[TSPU - Russias Decentralized Censorship System]].
